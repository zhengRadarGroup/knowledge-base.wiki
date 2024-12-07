# Using Pre-installed ISCE and Mintpy from group folder in Ganymede2 (G2)

For better management of storage in G2, a copy of ISCE and Mintpy is installed locally on our lab's group folder (`/mfs/io/groups/yzheng/tools/`) in G2. 

To use the pre-installed ISCE and Mintpy from the folder, the steps are:

### Step-1: Include the following conda initialize script in your `~/.bashrc` file:

```bash
# >>> conda initialize >>>
# !! Contents within this block are managed by 'conda init' !!
__conda_setup="$('/mfs/io/groups/yzheng/tools/miniforge/bin/conda' 'shell.bash' 'hook' 2> /dev/null)"
if [ $? -eq 0 ]; then
    eval "$__conda_setup"
else
    if [ -f "/mfs/io/groups/yzheng/tools/miniforge/etc/profile.d/conda.sh" ]; then
        . "/mfs/io/groups/yzheng/tools/miniforge/etc/profile.d/conda.sh"
    else
        export PATH="/mfs/io/groups/yzheng/tools/miniforge/bin:$PATH"
    fi
fi
unset __conda_setup
# <<< conda initialize <<<
```

### Step-2: Restart your terminal

Exit your terminal and reopen it. If `(base)` appears in front of your machine name. eg: `(base) [netid@login-01]`, it indicates the initialization from step-1 was successful.

### Step-3: Create an alias `load_insar` for easy activation

```bash
alias load_insar='conda activate insar; source /mfs/io/groups/yzheng/tools/conda-envs/insar/config.rc'
```

### Step-4: Test the installation

If the following commands run successfully, it indicates that the installation was successful

```bash
load_insar               # activate the insar conda environment
topsApp.py -h            # test ISCE-2 installation
smallbaselineApp.py -h   # test MintPy installation
```