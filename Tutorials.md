# Running brat
This tool has a lot of flexibility, but with increased flexibility comes increased risk of errors. Don't fret, these docs are here to help you :). Below you'll find tutorials and information for the various options of running `brat`.

## Parameters
Below you'll find a list of all the required/optional parameters and their explanations for `brat`. This page will also be displayed if you type `brat --help` into your terminal.

```bash
usage: brat    [-h] [--raw_seq_dir RAW_SEQ_DIR] [--metadata_file METADATA_FILE]
               [--out_dir_name OUT_DIR_NAME] [--profile PROFILE]
               [--fastq_screen_genomes FASTQ_SCREEN_GENOMES]
               [--fastq_screen_subset_num FASTQ_SCREEN_SUBSET_NUM] [--genome_fasta GENOME_FASTA]
               [--genome_name GENOME_NAME] [--gtf_file GTF_FILE] [--annot_col_name ANNOT_COL_NAME]
               [--transcript_type TRANSCRIPT_TYPE] [--read_length READ_LENGTH] [--refflat REFFLAT]
               [--ribosomal_int_list RIBOSOMAL_INT_LIST] [--run_rsem]
               [--extra_cutadapt_params EXTRA_CUTADAPT_PARAMS] [--extra_star_params EXTRA_STAR_PARAMS]
               [--extra_rsem_params EXTRA_RSEM_PARAMS] [--latency_wait LATENCY_WAIT]
               [--use_singularity] [--hyperthreaded] [--dry_run] [--unlock] [--version]

options:
  -h, --help            show this help message and exit
  --raw_seq_dir RAW_SEQ_DIR
                        The filepath to the directory containing raw sequencing files.
  --metadata_file METADATA_FILE
                        The filepath to the metadata file as a .csv. Your metadata file must contain at
                        least three columns: 'sampleid', 'forward', and 'reverse'.
  --out_dir_name OUT_DIR_NAME
                        The name of the output directory, default is 'brat_out'.
  --profile PROFILE     The filepath to the snakemake profile .yaml file you want to use.
  --fastq_screen_genomes FASTQ_SCREEN_GENOMES
                        The filepath to the .csv file containing names/urls to fastq screen possible
                        contaminant genomes. The file must contain two columns: 'genome_name' and
                        'url'. A pre-built .csv file is provided for you in the github repo at:
                        https://github.com/Comp-Bio-Pipeline-Dev-Team/brat.
  --fastq_screen_subset_num FASTQ_SCREEN_SUBSET_NUM
                        The number of reads to use for fastq screen contamination estimation, default
                        is 0 (0 means all reads). Note: using all reads can be very slow for large
                        datasets, fastq_screen default is 100000 reads.
  --genome_fasta GENOME_FASTA
                        The filepath to the genome fasta file.
  --genome_name GENOME_NAME
                        The name of the genome, e.g. hg38, mm10, etc.
  --gtf_file GTF_FILE   The filepath to the gtf annotation file.
  --annot_col_name ANNOT_COL_NAME
                        The column name in the gtf file that contains the gene names, default is
                        gene_id.
  --transcript_type TRANSCRIPT_TYPE
                        The type of transcripts in the gtf file that you want your reads aligned to,
                        default is exon. Note: exon is recommended for most use cases, unless using
                        bacterial/viral genome gtf files.
  --read_length READ_LENGTH
                        The length of the reads, if not specified, the pipeline will infer read length.
  --refflat REFFLAT     The filepath to the picard refflat file.
  --ribosomal_int_list RIBOSOMAL_INT_LIST
                        The filepath to the picard ribsomal interval list file.
  --run_rsem            Boolean, True or False, whether or not to run rsem quantification, default is
                        False.
  --extra_cutadapt_params EXTRA_CUTADAPT_PARAMS
                        Extra parameters to pass to cutadapt, written on a single line and enclosed in
                        single quotes.
  --extra_star_params EXTRA_STAR_PARAMS
                        Extra parameters to pass to STAR, written on a single line and enclosed in
                        single quotes.
  --extra_rsem_params EXTRA_RSEM_PARAMS
                        Extra parameters to pass to RSEM, written on a single line and enclosed in
                        single quotes.
  --latency_wait LATENCY_WAIT
                        The amount of time (in seconds) to wait for files to appear
  --use_singularity     If this parameter is specified, the workflow will run using singularity
                        containers instead of conda environments (default). NOTE: apptainer MUST be
                        installed to run this pipeline with singularity!
  --hyperthreaded       If this parameter is specified, your computer supports hyperthreading and the 
                        workflow will run with hyperthreading enabled (1.5 threads per core). If youre 
                        unsure, do NOT include this parameter.
  --dry_run             If this parameter is specified, you can practice running the workflow without
                        actually starting it
  --unlock              If this parameter is specified, it will unlock the snakemake workflow in case it 
                        was interrupted previously and left in a locked state.
  --version, -v         show programs version number and exit
```

## Required input files
There are 8 input files that you must provide when running `brat`.

| Input File                       | Type          | Additional Information          |
|-------------------------------|------------------|------------------|
| Raw sequences                            | `.fastq.gz`      | the RNA-seq samples you want analyzed.      |
| Metadata                            | `.csv`     | sample ids and associated forward and reverse files, see [below](#metadata-file).      |
| Workflow profile                            | `.yaml`      | sets computational resources that `brat` will use and coordinates with `slurm` executors. examples are provided [here](https://github.com/Comp-Bio-Pipeline-Dev-Team/brat/tree/main/files_for_users).     |
| FASTQ screen genomes                            | `.csv`     | the names of and links to possible contaminant genomes, see [below](#fastq-screen-genomes-file).      |
| Genome FASTA                            | `.fasta`, `.fa`     | the genome for your samples (i.e. human, mouse, E. coli, etc).      |
| Genome Annotation                            | `.gtf`     | the annotation file for your genome used to map your sequences to actual genes. this **must match** your genome `.fasta` file above!      |
| Genome RefFlat (picard)                            | `.refflat`     | translates genomic alignments to gene-level RNA-seq metrics (introns, exons, UTRs, ribosomal content) which are essential for RNA quality control and gene expression analysis.       |
| Genome rRNA interval list (picard)                            | `.txt`     | quantifies ribosomal RNA (rRNA) reads to assess quality, rRNA contamination, and gene-level RNA-seq metrics (introns, exons, UTRs). this list has the genomic coordinates for all rRNA genes.     |

### Configuring required CSVs 
There are 2 `.csv` files that are required inputs for `brat`:

#### **Metadata file**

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
> **For information on what to do if your FASTQs are in separate subdirectories, [see this FAQ](https://github.com/Comp-Bio-Pipeline-Dev-Team/bulk_rna_seq/wiki/FAQs-and-Troubleshooting#what-if-my-fastqs-are-separated-into-subdirectories)!**

#### **FASTQ screen genomes file**

The FASTQ screen genomes file is a bit more simple than the metadata file. This file contains the names and links to possible sample contaminant genomes. We've included a [pre-built file](https://github.com/Comp-Bio-Pipeline-Dev-Team/brat/blob/main/files_for_users/fastq_screen_genomes.csv) with common contaminants and links to their genome FASTAs. If you would like additional possible contaminants included, you're welcome to add them to the pre-built file, just make sure that its still in `.csv` format when you save it!

**Common contaminants we've included:**

| Contaminant                      | GCF          | Link          |
|-------------------------------|------------------|------------------|
| Acholeplasma laidlawii PG-8A                            | GCF_000018785.1_ASM1878v1      | https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/018/785/GCF_000018785.1_ASM1878v1/GCF_000018785.1_ASM1878v1_genomic.fna.gz       |
| Mesomycoplasma hyorhinis MCLD                            | GCF_000211295.1_ASM21129v1      | https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/211/295/GCF_000211295.1_ASM21129v1/GCF_000211295.1_ASM21129v1_genomic.fna.gz      |
| Metamycoplasma hominis ATCC-23114                            | GCF_000085865.1_ASM8586v1      | https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/085/865/GCF_000085865.1_ASM8586v1/GCF_000085865.1_ASM8586v1_genomic.fna.gz      |
| Mycoplasmopsis fermentans M64                            | GCF_000186005.1_ASM18600v1      | https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/186/005/GCF_000186005.1_ASM18600v1/GCF_000186005.1_ASM18600v1_genomic.fna.gz      |

## Execution
There are 2 execution options for `brat`; local and HPC (high performance compute cluster).

### Local
Local execution means that you aren't working with a job scheduler (slurm, PBS, etc.) and can work well when you only have a few small samples. Since `brat` was built using snakemake, local execution still requires a profile. We've provided a [local profile template](https://github.com/Comp-Bio-Pipeline-Dev-Team/brat/blob/main/files_for_users/local_profile.yml) for you that you're welcome to edit for your specific needs ([additional snakemake command-line parameters](https://snakemake.readthedocs.io/en/stable/getting_started/migration.html#command-line-interface)) or resource requirements.

> [!IMPORTANT] 
> If you want to run `brat` locally using singularity/apptainer images instead of conda environments, you **MUST** have `apptainer` installed! Please see the [section below](#deployment-method) for additional information. 

**An example of local execution:**

```bash
conda activate brat_v1.0.0

brat \
    --raw_seq_dir '/home/my_bulk_seqs' \
    --metadata_file 'metadata.csv' \
    --out_dir_name 'brat_out' \ ## this is the default name, can be changed 
    --profile 'mylocal_profile.yml' \ ## local execution profile
    --fastq_screen_genomes 'fastq_screen_genomes.csv' \ ## fastq screen contaminants 
    --fastq_screen_subset_num 0 \ ## default, includes all sequences
    --genome_fasta 'GRCh38.p14.genome.fa' \ ## the genome FASTA for your samples
    --genome_name 'GRCh38.p14' \ ## the name of this genome
    --gtf_file 'gencode.v48.annotation.gtf' \ ## the annotation file for your genome
    --annot_col_name 'gene_name' \ ## default is gene_id, this will work for most annotation files except for gencode ones
    --transcript_type 'exon' \ ## default is exon, this will work for most annotation files except for bacterial/viral ones
    --read_length 0 \ ## default, we will calculate the read length for you unless specified
    --refflat 'gencode.v48.annotation.refflat' \ ## picard refFlat file
    --ribosomal_int_list 'GRCh38.p14_ribosomal_interval_list_with_header.txt' \ ## picard rRNA interval list
## optional parameters!! ##
    --run_rsem \ ## if included, will run RSEM as an optional quantification method 
    --extra_cutadapt_params ' ' \
    --extra_star_params ' ' \
    --extra_rsem_params ' ' \
    --latency_wait 60 \ ## default is 60s, can be increased/decreased
    --use_singularity \ ## if included, will run with singularity/apptainer
    --dry_run ## if included, will pretend to run brat to check for file path errors before you actually run it 
```

We've included a handy `bash` script that lists all of the parameters above, so if you're lazy like me and don't want to type the command into your terminal every time you run `brat`, you can easily edit and run the [script](https://github.com/Comp-Bio-Pipeline-Dev-Team/brat/blob/main/files_for_users/run_brat_local.sh) instead. 

### HPC
HPC execution means that you're running `brat` on a high-performance compute cluster, which usually involves some sort of job scheduler (slurm, PBS, etc.). This is the preferred method for any bulk RNA-seq analysis due to high computational and storage demands. 

> [!IMPORTANT] 
> `brat` currently **only supports slurm execution**! If you would like us to build out support for additional job schedulers, please open an issue.  

HPC execution also requires a profile. This profile is incredibly important for communicating with slurm, managing job submissions, and resource requests. We've provided a [slurm profile template](https://github.com/Comp-Bio-Pipeline-Dev-Team/brat/blob/main/files_for_users/slurm_profile.yml) for you where we have already included the usual resources (time, memory, cores) required to run each step of `brat`. 

Most HPC cores support **hyperthreading**, meaning that each individual core has the ability to run multiple processes at once to increase computational efficiency. Some of the software tools used in `brat` support dividing up the computational work between multiple processes within a core (meaning they support **hyperthreading**). We have included an optional `--hyperthreaded` parameter to increase computational efficiency when running `brat` with an HPC. 

> [!IMPORTANT]
> Using the `--hyperthreaded` parameter is only recommended in an HPC context! _If you don't know if your computer/HPC supports hyperthreading, **do not** use it!_

Depending on the HPC you're running `brat` on, you'll most likely need to change the partition and account entries of the slurm profile template. If you're unsure what to put, consult the documentation for your HPC.

```yaml
default-resources:
    slurm_partition: "your_hpc_partition"
    slurm_account: "your_slurm_account"
```

> [!IMPORTANT] 
> If your `brat` run keeps failing due to lack of resources, please consult the `log` file for which steps need additional resources and adjust your slurm profile accordingly!

Typically, no computational processes should be run on the login node of an HPC, because of this, `brat` must be run in an interactive session or through a job submission. We've included a template `sbatch` [script](https://github.com/Comp-Bio-Pipeline-Dev-Team/brat/blob/main/files_for_users/run_brat_slurm.sh) for you (_note: this `sbatch` script is configured to AMC's HPC, Alpine and may need to be changed to fit your HPC requirements!_). 

**An example of HPC slurm execution:**

> [!IMPORTANT] 
> `brat` can usually be run with singularity/apptainer images rather than conda environments with HPC execution since most HPCs support singularity/apptainer installation. 

```bash
#!/bin/bash

#SBATCH --nodes=1 # use one node
#SBATCH --time=10:00:00 # 10h, make sure this is long enough to run the entire analysis
#SBATCH --account=amc-general # normal, amc, long, mem (use mem when using the amem partition) - THESE ARE AMC-ALPINE SPECIFIC
#SBATCH --partition=amilan # amilian, ami100, aa100, amem, amc - THESE ARE AMC-ALPINE SPECIFIC
#SBATCH --qos=normal 
#SBATCH --ntasks=1 # total processes/threads, shouldn't need more than this
#SBATCH --job-name=my_brat_run_DATE
#SBATCH --output=my_brat_run_DATE_%J.log ## consult this file if your brat run fails!
#SBATCH --mem=5G # suffix K,M,G,T can be used with default to M, brat uses <5G 
#SBATCH --mail-user=YOUR_EMAIL@SCHOOL.EDU
#SBATCH --mail-type=ALL ## will send you an email when this job starts, stops, or fails
#SBATCH --error=my_brat_run_DATE_%J.err ## consult this file if your brat run fails!

## THIS IS AMC-ALPINE SPECIFIC
module load miniforge/24.11.3-0
module load singularity/3.6.4
conda activate brat_v1.0.0

## if you're using relative paths: you may want to add this command to the sbatch script
## because if not, you have to submit job from within the directory your input files live in
## cd /home/mydir/

## THIS IS AMC-ALPINE SPECIFIC
## to use with apptainer/referencing singularity containers
## can add to your .bashrc so you dont have to include here
export SINGULARITY_CACHEDIR=/scratch/alpine/$USER 
export SINGULARITY_CACHDIR=/scratch/alpine/$USER
export SINGULARITY_TMPDIR=/scratch/alpine/$USER
export TMP=/scratch/alpine/$USER
export TMPDIR=/scratch/alpine/$USER
export TEMP=/scratch/alpine/$USER
export TEMPDIR=/scratch/alpine/$USER

## symlinking apptainer_cache so images aren't saved to home directory (not enough storage)
if [ -L "/scratch/alpine/$USER/apptainer_cache" ]; 
then
    echo "Singularity symlink already exists!"
else
    echo "Singularity symlink does not exist. Generating symlink..."
    ln -s /scratch/alpine/$USER/apptainer_cache ~/.singularity
fi

## adding brat directory to global path so you can execute brat from anywhere in your computer
## this can also be added to your .bashrc so you dont have to run it again like so:
## echo 'export PATH=/scratch/alpine/${USER}/brat/:$PATH' >> ~/.bashrc && source ~/.bashrc
export PATH=/scratch/alpine/${USER}/brat/:$PATH

## if you're getting this error: brat: command not found, run the command below
##chmod +x /scratch/alpine/$USER/brat/brat

## actually running brat
brat \
    --raw_seq_dir 'my_bulk_seqs' \
    --metadata_file 'metadata.csv' \
    --out_dir_name 'brat_out' \ ## this is the default name, can be changed 
    --profile 'slurm_profile.yml' \ ## slurm execution profile
    --fastq_screen_genomes 'fastq_screen_genomes.csv' \ ## fastq screen contaminants 
    --fastq_screen_subset_num 0 \ ## default, includes all sequences 
    --genome_fasta 'GRCh38.p14.genome.fa' \ ## the genome FASTA for your samples
    --genome_name 'GRCh38.p14' \ ## the name of this genome
    --gtf_file 'gencode.v48.annotation.gtf' \ ## the annotation file for your genome
    --annot_col_name 'gene_name' \ ## default is gene_id, this will work for most annotation files except for gencode ones
    --transcript_type 'exon' \ ## default is exon, this will work for most annotation files except for bacterial/viral ones
    --read_length 0 \ ## default, we will calculate the read length for you unless specified
    --refflat 'gencode.v48.annotation.refflat' \ ## picard refFlat file
    --ribosomal_int_list 'GRCh38.p14_ribosomal_interval_list_with_header.txt' \ ## picard rRNA interval list
## optional parameters!! ##
    --run_rsem \ ## if included, will run RSEM as an optional quantification method 
    --extra_cutadapt_params ' ' \
    --extra_star_params ' ' \
    --extra_rsem_params ' ' \
    --latency_wait 60 \ ## default is 60s, can be increased/decreased
    --use_singularity \ ## if included, will run with singularity/apptainer
    --hyperthreaded \ ## if included, hardware supports multiple threads per core (most HPCs) 
    --dry_run ## if included, will pretend to run brat to check for file path errors before you actually run it 
```

## Deployment method
The `conda` versus `apptainer` paradox: which do you use? Both methods of installing and accessing the software tools required for `brat` are perfectly okay, and the one you choose is ultimately up to personal preference. We've included a table of pros and cons below for your reference. 

>[!IMPORTANT]
> By default, **`brat` will run using `conda`** unless the `--use_singularity` flag is provided at run time!

|                       | Conda          | Apptainer/Singularity          |
|-------------------------------|------------------|------------------|
| **Pros**                           | - support for every OS (mac, windows, linux) <br> - well-known <br> - easy to use (mostly)      | - only requires `apptainer` installation (less computational overhead) <br> - software tools are pre-installed and ready for use <br> - all software tools are version-controlled with no conflicts      |
| **Cons**                           | - package dependency/version conflicts <br> - channel differences based on OS <br> - specific versions of packages may not be available for every OS     | - `apptainer` can only be installed on linux OS (for workarounds, see [here](https://github.com/Comp-Bio-Pipeline-Dev-Team/brat/wiki/Local-Execution-with-Apptainer))    |

> [!NOTE]
> The developers (madi) prefer to use `apptainer`/`singularity` over `conda` if possible 


# Resuming from a point of failure
If your `brat` run has failed, due to errors or lack of resources, you should be able to rerun it using the same command and parameters as before (including any fixes that were required on your end). When you rerun `brat`, it should restart where it left off, meaning that it shouldn't rerun any steps of the analysis that have already been completed. 

**Conditions where `brat` will rerun previously completed steps:**
- the name of the output directory has been changed or moved between runs 
- contents of the output directory have been deleted 
- the `tmp.brat` directory has been deleted 
- input file locations or contents have been changed 
- extra parameters have been added for cutadapt, STAR, or RSEM

*This list is by no means exhaustive, but it contains the most common reasons why `brat` will rerun certain steps.*

