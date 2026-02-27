If you have pertinent questions to add to this page, please submit an issue!

# What if my FASTQs are separated into subdirectories?

If your FASTQs are separated into subdirectories under one main directory, you can enter the path to the main directory under `--raw_seq_dir` and append the subdirectories to the file names in the metadata file.

**Example:**

If your FASTQs are in subdirectories under `/home/my_bulk_seqs`, you would still enter `--raw_seq_dir /home/my_bulk_seqs`, but edit your metadata file with the subdirectories for the associated files (see below).

| sampleid                      | forward          | reverse          |
|-------------------------------|------------------|------------------|
| s1                            | run1/s1_R1.fq.gz      | run1/s1_R2.fq.gz      |
| s2                            | run2/s2_R1.fq.gz      | run2/s2_R2.fq.gz      |
| s3                            | run3/s3_R1.fq.gz      | run3/s3_R2.fq.gz      |

`brat` will look for the `s1` FASTQs at `/home/my_bulk_seqs/run1/s1_R1.fq.gz` and `/home/my_bulk_seqs/run1/s1_R2.fq.gz`.

# How do I configure resources used by `brat`?

Resource usage is really only important when running `brat` on an HPC with slurm (or other job schedulers). Let's go through the [slurm workflow profile template](https://github.com/Comp-Bio-Pipeline-Dev-Team/brat/blob/main/files_for_users/slurm_profile.yml) we've provided more in-depth. All steps `brat` moves through are already included under `set-resources:` (please don't change these!). Under each step are the different resources that need to be requested. Let's use the pre-trimming FASTQC step as an example:

```yaml
set-resources:
    run_pretrimming_fastqc:
        runtime: 60
        mem: "1GB"
        cpus_per_task: 1
        nodes: 1
        slurm_extra: "'--qos=normal' '--output=logs/slurm/pretrimming_fastqc/%J.log' '--error=logs/slurm/pretrimming_fastqc/%J.err'"
```

These resource requests have already been optimized on test samples but its ultimately up to the user whether they should be changed or not. `brat` runs most steps on a per-sample basis to increase computational efficiency (excluding index and report generation). 
 
```yaml
runtime: the amount of time (in minutes) that it will take to run one of your samples (overestimation is better)
```

```yaml
mem: the amount of memory it will take to run one of your samples (in GB)
```

```yaml
cpus_per_task: the number of cores required to fulfill your memory request 
(in Alpine 1 core = 3.75GB of memory, so memory/3.75 = cpus_per_task)
```

```yaml
nodes: the number of nodes you want your jobs run on, this should usually just be 1.
NOTE: if this is more than 1, you MUST write code for inter-node connection/communication otherwise it will not take 
advantage of multi-node reservations (i.e. MPI, Open MPI, etc). 
```

Any additional slurm parameters should be placed here, a big one that most HPCs require is `--qos` which tells slurm if the jobs you're running will take more or less than 24 hours to run (most steps in `brat` should not require more than 24 hours to run). Other _highly recommended slurm parameters_ are the `.log`/`.err` files which capture additional information on a per-step basis (i.e. if your job fails and you're not sure why). We have already included these in the template so they shouldn't need to be changed unless you really want to. 

```yaml
slurm_extra: all parameters need to be enclosed in double quotes ("") with each parameter being enclosed in single quotes ('') within 
(i.e. "'--qos=normal'")
```

# `brat` started rerunning my analysis from the beginning even though multiple steps have already been completed?!

When you run analysis through `brat`, it looks for the needed input and output files based on their names and overall file paths. So, if you reran `brat` on partially completed analysis but changed the names/locations of input or output files that have already been created, `brat` won't be able to find them and will rerun the full analysis. 

For additional information on why `brat` may be rerunning your analysis when it doesn't need to, [see here](https://github.com/Comp-Bio-Pipeline-Dev-Team/brat/wiki/Tutorials#resuming-from-a-point-of-failure).

# Updates to singularity images haven't been applied to my `brat` install?

Sometimes the containers used by `brat` may need to be updated with bug fixes and/or improvements. If you have previously run `brat` using singularity, those older images may still be stored in your `.snakemake/singularity/` (local) or `apptainer_cache` (HPC) directory and as long as they exist, `brat` will not update them. To force `brat` to update the singularity images it uses, delete all hashed images out of the appropriate directory - this will prompt `brat` to update all images to the newest version. 

# How do I know if my bulk RNA-seq analysis is ready for the next steps?

Please see [this section](https://github.com/Comp-Bio-Pipeline-Dev-Team/brat/wiki/Beyond-the-Report) we wrote on interpreting the final report (`brat_run_report.html`) and possible next steps. 