Below you'll find tutorials for the various options of running brat along with information on how to format the 2 required `.csv` input files. 

# Running brat
This tool has a lot of flexibility, but with increased flexibility comes increased risk of errors. Don't fret, these docs are here to help you :)

## Parameters
Below you'll find a list of all the required/optional parameters and their explanations for `brat`. This page will also be displayed if you type `brat --help` into your terminal.

```bash
usage: brat.py [-h] [--raw_seq_dir RAW_SEQ_DIR] [--metadata_file METADATA_FILE] [--out_dir_name OUT_DIR_NAME] [--profile PROFILE] [--fastq_screen_genomes FASTQ_SCREEN_GENOMES]
               [--fastq_screen_subset_num FASTQ_SCREEN_SUBSET_NUM] [--genome_fasta GENOME_FASTA] [--genome_name GENOME_NAME] [--gtf_file GTF_FILE] [--annot_col_name ANNOT_COL_NAME]
               [--read_length READ_LENGTH] [--refflat REFFLAT] [--ribosomal_int_list RIBOSOMAL_INT_LIST] [--run_rsem] [--extra_cutadapt_params EXTRA_CUTADAPT_PARAMS]
               [--extra_star_params EXTRA_STAR_PARAMS] [--extra_rsem_params EXTRA_RSEM_PARAMS] [--latency_wait LATENCY_WAIT] [--use_singularity] [--dry_run]

options:
  -h, --help            show this help message and exit
  --raw_seq_dir RAW_SEQ_DIR
                        The filepath to the directory containing raw sequencing files.
  --metadata_file METADATA_FILE
                        The filepath to the metadata file as a .csv. Your metadata file must contain at least three columns: 'sampleid', 'forward', and 'reverse'.
  --out_dir_name OUT_DIR_NAME
                        The name of the output directory, default is 'brat_out'.
  --profile PROFILE     The filepath to the snakemake profile .yaml file you want to use.
  --fastq_screen_genomes FASTQ_SCREEN_GENOMES
                        The filepath to the .csv file containing names/urls to fastq screen possible contaminant genomes. The file must contain two columns: 'genome_name' and 'url'. A
                        pre-built .csv file is provided for you in the github repo at: https://github.com/Comp-Bio-Pipeline-Dev-Team/bulk_rna_seq.
  --fastq_screen_subset_num FASTQ_SCREEN_SUBSET_NUM
                        The number of reads to use for fastq screen contamination estimation, default is 0 (0 means all reads). Note: using all reads can be very slow for large
                        datasets, fastq_screen default is 100000 reads.
  --genome_fasta GENOME_FASTA
                        The filepath to the genome fasta file.
  --genome_name GENOME_NAME
                        The name of the genome, e.g. hg38, mm10, etc.
  --gtf_file GTF_FILE   The filepath to the gtf annotation file.
  --annot_col_name ANNOT_COL_NAME
                        The column name in the gtf file that contains the gene names, default is gene_id.
  --read_length READ_LENGTH
                        The length of the reads, if not specified, the pipeline will infer read length.
  --refflat REFFLAT     The filepath to the picard refflat file.
  --ribosomal_int_list RIBOSOMAL_INT_LIST
                        The filepath to the picard ribsomal interval list file.
  --run_rsem            Boolean, True or False, whether or not to run rsem quantification, default is False.
  --extra_cutadapt_params EXTRA_CUTADAPT_PARAMS
                        Extra parameters to pass to cutadapt, written on a single line and enclosed in single quotes.
  --extra_star_params EXTRA_STAR_PARAMS
                        Extra parameters to pass to STAR, written on a single line and enclosed in single quotes.
  --extra_rsem_params EXTRA_RSEM_PARAMS
                        Extra parameters to pass to RSEM, written on a single line and enclosed in single quotes.
  --latency_wait LATENCY_WAIT
                        The amount of time (in seconds) to wait for files to appear
  --use_singularity     If this parameter is specified, the workflow will run using singularity containers instead of conda environments (default). NOTE: apptainer MUST be installed to
                        run this pipeline with singularity!
  --dry_run             If this parameter is specified, you can practice running the workflow without actually starting it
```

## Configuring required CSVs 
There are 2 `.csv` files that are required inputs for `brat`:

### **Metadata file**

The metadata file **must have** at least 3 columns; `sampleid`, `forward`, and `reverse`. 

   - `sampleid`: contains all Sample IDs that will be put into `brat`. These will be used as a key for the input FASTQs and to name the associated output files. 
   - `forward`: the full file name of the _forward_ read (R1) for the associated Sample ID.
   - `reverse`: the full file name of the _reverse_ read (R2) for the associated Sample ID. 

**Example:**

| sampleid                      | forward          | reverse          |
|-------------------------------|------------------|------------------|
| s1                            | s1_R1.fq.gz      | s1_R2.fq.gz      |
| s2                            | s2_R1.fq.gz      | s2_R2.fq.gz      |
| s3                            | s3_R1.fq.gz      | s3_R2.fq.gz      |

> [!IMPORTANT] 
> The `forward` and `reverse` columns should only include the file names, **not** the full path to the files. The path to the FASTQs should be given to the `--raw_seq_dir` input parameter. This allows for flexibility in the location of the FASTQs without needing to change the metadata file. 
>
> - `--raw_seq_dir`:
>    - assumes that all FASTQs are in the same directory 
>    - can take the name of a symlinked directory
>    - can take relative or absolute file paths
>
> **Example:** 
>
> If your FASTQs are located at `/home/my_bulk_seqs`, you would enter `--raw_seq_dir /home/my_bulk_seqs`. `brat` will look for `s1_R1.fq.gz` at `/home/my_bulk_seqs/s1_R1.fq.gz`. 
>
> **For information on what to do if your FASTQs are in separate subdirectories, see this FAQ!**


### **FASTQ screen genomes file**


## Execution

### Local

### HPC

## Deployment method

### Apptainer

### Conda

## Resuming from a point of failure