# Installation of GMTSAR on Ganymede2 (G2)

This document provides a reproducible workflow to install GMTSAR on the Ganymede2 (G2) cluster without sudo privileges. Because G2 is not Ubuntu/Fedora and system packages cannot be installed by users, we build GMTSAR inside a Singularity (Apptainer) container based on Ubuntu, and install it into the user’s local directory.

## Summary

- No sudo on G2; do not use apt/yum on the host.
- Use Singularity to run an Ubuntu 22.04 user-space environment.
- Install all dependencies inside the container with apt. 
- Build GMTSAR inside the container.
- Move the installed GMTSAR SIF to a local directory in \titan\yzheng, then add to PATH.
- Run GMTSAR through Singularity


## Prerequisites

1. A G2 account with a home directory and quota.
2. Singularity module available on the cluster.

Check Singularity:
```bash
singularity --version
```
Expected output:
```
singularity version X.XX.X
```
If not available:

```bash
module avail singularity
module load singularity
singularity --version
```

Some systems may use `apptainer` instead of `singularity`.

---

## Directory Setup

We are going to create the containers in the lab's storage space "\titan\yzheng". So edit the following lines accordingly.  
```bash
cd \titan\yzheng\<your_foldername>
mkdir -p containers
cd containers
```

## Installation 

### Step 1: Create a Singularity definition file 

Call it `gmtsar_latest.def`. The definition file has to be created inside `\titan\yzheng\<your_foldername>\containers\`. Note: You will have to edit the `orbits` folder mentioned in `line 67`. 
```
Bootstrap: docker
From: ubuntu:22.04

%labels
    Maintainer "Rishabh (GMTSAR on Singularity)"
    Software   "GMTSAR (master) + GMT 6 on Ubuntu 22.04"
    Created    "Built via Sylabs Cloud or local build"
    Notes      "Configure with /orbits (bind your host orbits folder to /orbits at runtime)."

%environment
    # Noninteractive apt and common env
    export DEBIAN_FRONTEND=noninteractive
    export LC_ALL=C
    export LANG=C

    # GMTSAR install prefix inside the image
    export GMTSAR=/opt/GMTSAR

    # Ensure GMTSAR scripts are always on PATH inside the container
    export PATH=/opt/GMTSAR/bin:/usr/local/GMTSAR/bin:/usr/local/bin:$PATH

    # HDF5 serial path commonly used on Ubuntu
    export LD_LIBRARY_PATH=/usr/lib/x86_64-linux-gnu/hdf5/serial:$LD_LIBRARY_PATH

%post
    set -e

    # Base toolchain + dependencies for GMT/GMTSAR
    apt-get update && \
    apt-get install -y --no-install-recommends \
        build-essential gcc g++ gfortran make autoconf automake libtool \
        git wget curl ca-certificates pkg-config csh \
        cmake ninja-build \
        libtiff-dev libhdf5-dev libnetcdf-dev libfftw3-dev \
        libgdal-dev gdal-bin \
        liblapack-dev libblas-dev \
        libpcre2-dev libglib2.0-dev \
        libcurl4-openssl-dev libssl-dev zlib1g-dev libxml2-dev \
        gmt gmt-dcw gmt-gshhg libgmt-dev \
        parallel && \
    rm -rf /var/lib/apt/lists/*

    # Sanity: GMT must be present and discoverable
    gmt --version
    gmt-config --version

    # ---- Build latest GMTSAR (today's master) ----
    cd /opt
    git clone --depth 1 --branch master https://github.com/gmtsar/gmtsar GMTSAR
    cd GMTSAR

    # Regenerate configure script
    autoconf

    # Use GMT's own include/lib flags so gmt.h and libgmt are found.
    # Also include HDF5 serial include/lib paths which some preprocessors expect.
    export CPPFLAGS="$(gmt-config --cflags) -I/usr/include/hdf5/serial ${CPPFLAGS}"
    export LDFLAGS="$(gmt-config --ldflags) -L/usr/lib/x86_64-linux-gnu/hdf5/serial ${LDFLAGS}"

    # Fix modern toolchain behavior (duplicate tentative globals):
    #   -fcommon returns to legacy GCC handling
    #   -Wl,-z,muldefs tolerates remaining multiple definitions at link time
    export CFLAGS="-fcommon ${CFLAGS}"
    export LDFLAGS="-Wl,-z,muldefs ${LDFLAGS}"

    # Configure to look for orbits at /orbits (bind your host folder to /orbits at runtime)
    ./configure --with-orbits-dir=/orbits

    # Build & install
    make -j"$(nproc)"
    make install

    # Record the exact commit used for traceability
    git -C /opt/GMTSAR rev-parse HEAD > /opt/GMTSAR/BUILD_COMMIT || true

%test
    # Lightweight smoke tests (don't fail the build if tools just print usage)
    esarp || true
    p2p_processing.csh -h || true
    gmt --version || true
    echo "GMTSAR commit: $(cat /opt/GMTSAR/BUILD_COMMIT 2>/dev/null || echo unknown)"

%runscript
    # Allow: singularity run image.sif <command> [args...]
    exec "$@"
```
### Step 2: Build the image (without sudo)
The G2 cluster supports remote building. This offloads the build to Sylab Cloud. If you have not setup an account in Sylab Cloud, then run the below `intermediate step` before `Step 2`. 
```bash
singularity build --remote gmtsar_latest.sif gmtsar_latest.def
```

### Intermediate Step: Sylab account
Check remotes & version. 
```bash
singularity remote list
```
Output: 
```
NAME         URI              DEFAULT?  GLOBAL?  EXCLUSIVE?  SECURE?
SylabsCloud  cloud.sylabs.io  ✓         ✓                    ✓
```
If you don't see any output, then login to Sylabs Cloud by: 
```bash
singularity remote login SylabsCloud
```
If you don't have a Sylabs Cloud account, then follow the steps suggested by the error message. You'll be prompted to authenticate in the browser and paste back a token. (If your cluster has no browser, generate a token on another machine and paste it here.)
> Non‑interactive alternative (if your shell can’t open a browser):
> 
>  - Go to [https://cloud.sylabs.io/](https://cloud.sylabs.io/) (from any machine), sign in, create a **Personal Access Token**.
>  - Back on the cluster:
> ```bash
> export SINGULARITY_TOKEN=<paste_your_token_here>
> singularity remote login --token $SINGULARITY_TOKEN SylabsCloud
> ```
> - Ensure the default is SylabsCloud
> ```bash
> singularity remote use SylabsCloud
> ```
Then run Step 2 (above) to install GMTSAR in the container. 

### Test 
Use GMTSAR scripts from the container folder `\titan\yzheng\<your_foldername>\containers\` using: 
```bash
singularity exec --bind "$PWD:$PWD" gmtsar_latest.sif esarp
```
To run the GMTSAR scripts from any folder, add these lines to your `~/.bashrc` configuration file: 
```
export GMTSAR_SIF="/titan/yzheng/<your_foldername>/containers/gmtsar_latest.sif"
export GMTSAR_ORBITS="/titan/yzheng/<your_foldername>/softwares/gmtsar/orbits"
alias gmtsar_exec='singularity exec --bind "$PWD:$PWD" --bind "$GMTSAR_ORBITS:/orbits" "$G
MTSAR_SIF"'
alias gmtsar_shell='singularity exec --bind "$PWD:$PWD" --bind "$GMTSAR_ORBITS:/orbits" "$
GMTSAR_SIF" bash'
```
Run: 
```bash
source ~/.bashrc
```
And test a few GMTSAR scripts by running: 
```bash
gmtsar_exec esarp
```
Output: 
```
esarp [GMTSAR] - Produce SAR processed image

Usage: /opt/GMTSAR/bin/esarp filein.PRM fileout.SLC [R4]
```
Try NISAR processing script `p2p_processing_nsr.csh` using: 
```bash
gmtsar_exec p2p_processing_nsr.csh
```
Output: 
```
Usage: p2p_processing.csh SAT master_image aligned_image [configuration_file]

Example: p2p_processing.csh ALOS IMG-HH-ALPSRP055750660-H1.0__A IMG-HH-ALPSRP049040660-H1.0__A [config.alos.txt]

    Put the data and orbit files in the raw folder, put DEM in the topo folder
    The SAT needs to be specified, choices with in ERS, ENVI, ALOS, ALOS_SLC, ALOS2, ALOS2_SCAN, ALOS4
    S1_STRIP, S1_TOPS, ENVI_SLC, CSK_RAW, CSK_SLC, CSG, TSX, RS2, GF3, LT1 NSR_A NSR_B

    Make sure the files from the same date have the same stem, e.g. aaaa.tif aaaa.xml aaaa.cos aaaa.EOF, etc

    If the configuration file is left blank, the program will generate one
    with default parameters
```