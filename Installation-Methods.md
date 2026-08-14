> [!IMPORTANT]
> Since `brat` is (mostly) written in python, you will need to install the required core dependencies into a conda environment for `brat` to run! These dependencies are included in the versioned `brat.yaml` file. 
>
> _This conda environment **should be fairly small** since it **does not include** any of the bioinformatics tools that `brat` references and manages internally!_

![](https://github.com/Comp-Bio-Pipeline-Dev-Team/brat/blob/drybones/brat_installation_diagram.png)


# Quick install instructions

## Option 1a: clone GitHub repository
 
```bash
## clone github repo
git clone https://github.com/Comp-Bio-Pipeline-Dev-Team/brat.git

## add brat to global path
## this will need to be repeated every time you want to run brat unless
## added to .bashrc/.zshrc
export PATH=/full/path/to/brat/:$PATH

## install brat conda environment
conda env create -f /full/path/to/brat/files_for_users/brat.yml 

## activate brat and verify installation
conda activate brat_v1.0.0
brat --help
```

## Option 1b: download tarball from releases

```bash
## NOTE: madi needs to fix this link!! it wont work until we publish our first release!
wget https://github.com/Comp-Bio-Pipeline-Dev-Team/brat/archive/brat_v1.0.0.tar.gz
tar -zxvf brat_v1.0.0.tar.gz

## optional clean up
rm -r brat_v1.0.0.tar.gz

## add brat to global path
## this will need to be repeated every time you want to run brat unless
## added to .bashrc/.zshrc
export PATH=/full/path/to/brat/:$PATH

## install brat conda environment
conda env create -f /full/path/to/brat/files_for_users/brat.yml 

## activate brat and verify installation
conda activate brat_v1.0.0

## OPTIONAL: install apptainer
## conda install conda-forge::apptainer
brat --help
```
# Detailed install instructions

## Step 1: download the latest stable version of `brat`

The two methods for downloading the latest stable version of `brat` are outlined below. 

### Option 1a: clone GitHub repository 

To download the latest stable version of `brat`, first clone the [GitHub repository](https://github.com/Comp-Bio-Pipeline-Dev-Team/brat) in your preferred method.

> [!IMPORTANT]
> `brat` will be cloned to the location you call either of the following commands from in your computer! Be sure to take note of that location or move it somewhere more memorable. 

```bash
## clone via https
git clone https://github.com/Comp-Bio-Pipeline-Dev-Team/brat.git
```
### Option 1b: download tarball from releases 

If you prefer not to use git, you can also pull the latest stable version of `brat` by downloading and unpacking the tarball.

> [!IMPORTANT]
> `brat` will be placed in the location you unzipped the `.tar.gz` file at! Take note of this location or move `brat` elsewhere. 

```bash
## NOTE: madi needs to fix this link!! it wont work until we publish our first release!
wget https://github.com/Comp-Bio-Pipeline-Dev-Team/brat/archive/brat_v1.0.0.tar.gz
tar -zxvf brat_v1.0.0.tar.gz

## optional clean up
rm -r brat_v1.0.0.tar.gz
```

## Step 2: add `brat` executable to global path 

Regardless of which option you chose above in step 1, you'll next add the full (absolute) path to `brat` to your global path so that the `brat` executable can always be located and verify that it was successful (you should now see the path to `brat` listed first). 

```bash
export PATH=/full/path/to/brat/:$PATH
echo $PATH
```
> [!NOTE]
> You will need to rerun the command above **before every `brat` run** unless you add it to your `~/.bashrc` (or `~/.zshrc` if you're on a mac)!
> ```bash
> echo 'export PATH=/full/path/to/brat/:$PATH' >> ~/.bashrc && source ~/.bashrc
> ```

## Step 3: install core `python` and `snakemake` dependencies required by `brat`

Now, install the `brat` conda environment using the `.yml` file which can be found on the [repository here](https://github.com/Comp-Bio-Pipeline-Dev-Team/brat/blob/main/files_for_users/brat.yml) and is included in the `brat` directory that you cloned or downloaded/unpacked above. This environment `.yml` can be installed via `mamba` or `pixi` as well. 

```bash
conda env create -f /full/path/to/brat/files_for_users/brat.yml 
```

## Step 4: validate `brat` installation 

To verify the installation run the commands below.

```bash
conda activate brat_v1.0.0
brat --help
```

# Optional: Install apptainer

> [!IMPORTANT]
> If you plan to run `brat` using singularity images on an HPC, _**before installing `apptainer`/`singularity`, first check that it isn't already present on the HPC**_ (HPCs will most likely already have `apptainer`/`singularity` installed)!

If you would like to run `brat` using singularity images rather than conda environments, you will need to install `apptainer` ([see more information about which to choose here](https://github.com/Comp-Bio-Pipeline-Dev-Team/brat/wiki/Tutorials#deployment-method)). **Sadly, `apptainer` installation is only supported for linux OS ([see workarounds here](https://github.com/Comp-Bio-Pipeline-Dev-Team/brat/wiki/Local-Execution-with-Apptainer)).**

`apptainer` install via `conda` (if supported):

```bash
conda activate brat_v1.0.0
conda install conda-forge::apptainer
```