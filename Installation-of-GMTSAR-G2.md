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
