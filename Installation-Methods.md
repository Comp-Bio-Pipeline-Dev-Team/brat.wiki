> [!IMPORTANT]
> Since `brat` is (mostly) written in python, you will need to install the required core dependencies into a conda environment for `brat` to run! These dependencies are included in the versioned `brat.yaml` file. 
>
> _This conda environment **should be fairly small** since it **does not include** any of the bioinformatics tools that `brat` references and manages internally!_

<img width="1800" height="2058" alt="brat_installation_diagram" src="https://github.com/user-attachments/assets/bbd69a64-9ceb-416f-bb7f-b6b4586f0e75" />


# Development Version

## Quick install instructions
 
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

To install the current development version of `brat`, first clone the [GitHub repository](https://github.com/Comp-Bio-Pipeline-Dev-Team/brat) in your preferred method.

> [!IMPORTANT]
> `brat` will be cloned to the location you call either of the following commands from in your computer! Be sure to take note of that location or move it somewhere more memorable. 

```bash
## clone via https
git clone https://github.com/Comp-Bio-Pipeline-Dev-Team/brat.git
```

Next, add the full (absolute) path to `brat` to your global path so that the `brat` executable can always be located and verify that it was successful (you should now see the path to `brat` listed first). 

```bash
export PATH=/full/path/to/brat/:$PATH
echo $PATH
```
> [!NOTE]
> You will need to rerun the command above **before every `brat` run** unless you add it to your `~/.bashrc` (or `~/.zshrc` if you're on a mac)!
> ```bash
> echo 'export PATH=/full/path/to/brat/:$PATH' >> ~/.bashrc && source ~/.bashrc
> ```

Now, install the `brat` conda environment using the `.yml` file which can be found on the [repository here](https://github.com/Comp-Bio-Pipeline-Dev-Team/brat/blob/main/files_for_users/brat.yml) and is included in the `brat` directory that you cloned above.

```bash
conda env create -f /full/path/to/brat/files_for_users/brat.yml 
```

To verify the installation run the commands below.

```bash
conda activate brat_v1.0.0
brat --help
```

## Optional: Install apptainer 

If you would like to run `brat` using singularity images rather than conda environments, you will need to install `apptainer` ([see more information about which to choose here](https://github.com/Comp-Bio-Pipeline-Dev-Team/brat/wiki/Tutorials#deployment-method)). **Sadly, `apptainer` installation is only supported for linux OS ([see workarounds here](https://github.com/Comp-Bio-Pipeline-Dev-Team/brat/wiki/Local-Execution-with-Apptainer)).**

`apptainer` install via `conda` (if supported):

```bash
conda activate brat_v1.0.0
conda install conda-forge::apptainer
```

# From Pre-Compiled Binary (source)

## Quick install instructions 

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

Installing `brat` from pre-compiled binaries is similar to installing the development version. You will first pull the `.tar.gz` file and unzip it.

> [!IMPORTANT]
> `brat` will be placed in the location you unzipped the `.tar.gz` file at! Take note of this location or move `brat` elsewhere. 

```bash
## NOTE: madi needs to fix this link!! it wont work until we publish our first release!
wget https://github.com/Comp-Bio-Pipeline-Dev-Team/brat/archive/brat_v1.0.0.tar.gz
tar -zxvf brat_v1.0.0.tar.gz

## optional clean up
rm -r brat_v1.0.0.tar.gz
```

From this point on, all installation instructions are exactly the same as the development version. I've also repeated them below for your convenience, but if you would like further information, [see above](#development-version). 