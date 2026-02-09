

This guideline establishes clear, practical expectations for fair and efficient use of our group’s shared computing resources on Ganymede2's c-07-06, c-07-07, and g-07-06 nodes, so that all members of the group can make steady research progress.  

## Available Resources:  
The group has access to:  

- 3 nodes with 128 CPUs each:  
  - c-07-06  
  - c-07-07  
  - g-07-06 (also equipped with GPUs)  

Each node has **755 GB** of memory.  

All three nodes are shared group resources.  

> [!TIP]
> Some useful resources for getting started with HPCs:
> - [UTD HPC Guide](https://docs.circ.utdallas.edu/user-guide/intro-to-hpc/index.html)
> - [YouTube tutorials on running jobs in SLURM](https://www.youtube.com/playlist?list=PL7kL5D8ITGyUO4_x5EvVmZ6_NBV0RnDF-)

## Core Best Practice Guidelines:  
1. Shared access over maximum personal throughput.  
2. Use what you need: no more, no less.  
3. Avoid fully blocking others unless truly necessary.  
4. Communicate before taking up very large allocations.  

## CPU Usage Across All Three Nodes  

### A. Normal Use (Default)  
Users may freely run jobs on any single node at a time.  
Users should request only the number of CPUs they actually need (using the parameter `-n` or appropriate Slurm flags), rather than defaulting to all 128.  
Requesting more CPUs or nodes than necessary can reduce efficiency or slow down jobs, so users are encouraged to match resources to their workload.  

### B. Fully Occupying Multiple Nodes — Restricted Use  
Fully occupying two or more nodes at the same time (e.g., 256+ CPUs total) is allowed only if ALL of the following are true:  

**Technical necessity:**  
The workload genuinely requires near-full usage of multiple nodes (e.g.: processing large time series for a tight deadline such as conferences, paper revisions, etc.)  

**Communication in advance:**  
Before submitting such jobs, the user should notify the Slack channel #hpc with a brief message such as:  

> “I plan to run a job using all CPUs on [nodes] from [start time] to [end time]. Please let me know if this conflicts with your work.”  

All HPC-related communications should be done in Slack channels (preferably #hpc) rather than individual messages, for transparency among all group members.  

**Willingness to yield:**  
If another group member also has an urgent need for resources, the user should be prepared to release at least one node in a reasonable timeframe.  

### C. Multi-Node but Partial Use  
Using multiple nodes partially (e.g., less than 32 CPUs per node) is generally acceptable and preferred over fully occupying multiple nodes, as it leaves room for others to run jobs.  

## GPU Usage on g-07-06:  
Because g-07-06 is both a CPU node and the only GPU node, it requires extra consideration:  

CPU-only jobs may run on g-07-06, but users should prefer c-07-06 or c-07-07 when GPUs are not needed.  

## Memory Usage Across All Three Nodes (Slurm)  
Each node has **755 GB** of RAM.  

### A. Normal Use (Default)  
Users should explicitly request a reasonable amount of memory that matches their job’s needs (e.g., `--mem=XXXG` or `--mem-per-cpu=XXXG`). Usually **8–256 GB** of memory should be sufficient depending on the type of task.  
Users are encouraged to start with a conservative estimate and increase it if necessary, rather than over-requesting by default.  

### B. Specifying No Memory Limit (`--mem=0`) — Restricted Use  
Setting `--mem=0` (or otherwise requesting unlimited memory) effectively allows a job to use the entire 755 GB of a node, which can disrupt or block other users’ jobs on the same node.  

Therefore:  

- Users should avoid specifying `--mem=0` or equivalent unlimited memory requests, except in exceptional circumstances where it is technically justified.  
- If a job truly requires access to most or all of a node’s memory, this should be treated the same as fully occupying a node:  
  - The user should notify the #hpc Slack channel in advance, and  
  - Be prepared to yield if another group member has an urgent need for the node.  

> [!IMPORTANT] 
> For best practice, users are recommended to:
> - Request memory and nodes in a way that reflects their actual usage rather than worst-case scenarios.  
> - Monitor CPU core or memory consumption of their jobs and adjust future requests accordingly.  
> - Cancel or modify jobs that are clearly using far fewer (or far more) CPU cores or memory than requested.  
