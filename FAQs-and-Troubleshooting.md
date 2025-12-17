If you have ideas for questions to add to this page, please submit an issue!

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

Instructions on how to define/alter resources in the workflow profile `.yaml` file. Make note of how to define threads based on whether your system can handle hyper-threading or not!!

# `brat` started rerunning my analysis from the beginning even though multiple steps have already been completed!

When you run analysis through `brat`, it looks for the needed input and output files based on their names and overall file paths. So, if you reran `brat` on partially completed analysis but changed the names/locations of input or output files that have already been created, `brat` won't be able to find them and will rerun the full analysis. 

For additional information on why `brat` may be rerunning your analysis when it doesn't need to, [see here](https://github.com/Comp-Bio-Pipeline-Dev-Team/brat/wiki/Tutorials#resuming-from-a-point-of-failure).

# How do I know if my bulk RNA-seq analysis is ready for the next steps?

Please see [this section](https://github.com/Comp-Bio-Pipeline-Dev-Team/brat/wiki/Beyond-the-Report) we wrote on interpreting the final report (`brat_run_report.html`) and possible next steps. 