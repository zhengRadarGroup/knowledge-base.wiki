# Using Pre-installed ISCE and Mintpy from '/data' directory in Radar 1 and Radar 2

To overcome the limitations from OIT team on the total no. of inodes in the home directory, a copy of ISCE and Mintpy is installed locally on the `/data` directory of radar1 and radar2. In addition to reducing the no. of nodes in the `/home` directory, the pre-installed ISCE and Mintpy provide faster computation speed than having ISCE and Mintpy in the `/home` directory.

To use the pre-installed ISCE and Mintpy in the `/data` directory, the steps are:

### Step-1: Include the following conda initialize script in your `~/.bashrc` file:

```bash
# >>> conda initialize >>>
# !! Contents within this block are managed by 'conda init' !!
__conda_setup="$('/data/common-tools/miniforge/bin/conda' 'shell.bash' 'hook' 2> /dev/null)"
if [ $? -eq 0 ]; then
    eval "$__conda_setup"
else
    if [ -f "/data/common-tools/miniforge/etc/profile.d/conda.sh" ]; then
        . "/data/common-tools/miniforge/etc/profile.d/conda.sh"
    else
        export PATH="/data/common-tools/miniforge/bin:$PATH"
    fi
fi
unset __conda_setup

if [ -f "/data/common-tools/miniforge/etc/profile.d/mamba.sh" ]; then
    . "/data/common-tools/miniforge/etc/profile.d/mamba.sh"
fi
# <<< conda initialize <<<
```

>[!warning]
>If you already have conda initialization script in your `~/.bashrc` file due to a previous installation of ISCE and minty, you will need to comment out the old initialization script or delete it.

### Step-2: Restart your terminal

Exit your terminal and reopen it. If `(base)` appears in front of your machine name. eg: `(base) netid@radar1:`, it indicates the initialization from step-1 was successful.

### Step-3: Create an alias `load_insar` for easy activation

```bash
alias load_insar='conda activate insar; source /data/common-tools/conda-envs/insar/config.rc'
```

### Step-4: Test the installation

If the following commands run successfully, it indicates that the installation was successful

```bash
load_insar               # activate the insar conda environment
topsApp.py -h            # test ISCE-2 installation
smallbaselineApp.py -h   # test MintPy installation
```