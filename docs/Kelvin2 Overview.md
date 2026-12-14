# Kelvin2 Overview

The NI-HPC centre hosts the Kelvin2 research cluster.
Kelvin2 runs on an Enterprise Linux 8 (EL8) operating system.
Below we list the resources available. Full per-node details are on the [Kelvin2 Hardware](Kelvin2 Hardware.md) page, and the partitions you can submit to are listed on the [Running Jobs](Running Jobs.md) page.

## System diagram

![Kelvin2 system diagram: users connect by SSH to a login node, submit jobs with sbatch or srun to the Slurm scheduler, and jobs run on compute nodes that read and write the Home and Scratch2 file systems. McClayRDS is reachable from the login nodes.](assets/HPC_workflow.png)

## Compute

- 109 x 128-core Dell PowerEdge R6525 compute nodes with dual AMD EPYC 7702 64-core processors (768GiB or 1TiB RAM). 94 of these are in the general partitions; the rest are the `k2-sandbox` node and nodes reserved for specific research groups.
- 2 x 128-core AMD EPYC 7773X "X Series" nodes (1TiB RAM).
- 8 high-memory nodes (2TiB RAM).
- 32 x NVIDIA Tesla V100 GPUs in 8 nodes.
- 16 x NVIDIA Tesla A100 GPUs in 4 nodes (one of these nodes has its GPUs partitioned into MIG slices).
- 4 x NVIDIA H100 GPUs in 1 node.
- 4 x Intel Data Center GPU Max 1100 GPUs in 1 node.
- 8 x AMD Instinct MI300X GPUs in 1 node.
- EDR InfiniBand (100 Gb/s) interconnect.
- 2PB Lustre parallel file system for scratch storage.

## Storage

There are 4 pools of storage on Kelvin2 :

### Home
        
    /users/"username"
- Default place that users login to.
- 50GB/100K file quota.
- No automated file deletion - therefore good to store smaller/compressed longer term data.

### Scratch
        
    /mnt/scratch2/users/"username"
 - Large, shared storage area
 - No Quota
 - Temporary data solution - once per month a purge will delete any data that hasn't been accessed in the previous 3 months.
 - Mainly used for storing data that is necessary to running jobs and storing their output.
 - Once results are output, permanent data should be moved to longer term storage ( Home/McClayRDS ).

### Temp

    /tmp

- Local scratch disk on nodes.
- Data will be automatically deleted when session ends.

### McClayRDS

    /mnt/autofs/mcclayrds-projects
    
- QUB users only
- Available only from  login and data movement nodes, not compute nodes.
- Group quotas enabled.
- Replicated to secondary site.
- To apply for storage on McClayRDS, contact the Research Data Management team [here](https://libguides.qub.ac.uk/ResearchDataManagement/Introduction).
