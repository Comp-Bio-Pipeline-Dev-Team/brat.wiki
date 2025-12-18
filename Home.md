Welcome to the brat (**B**ulk **R**na-seq **A**nalysis **T**ool) wiki!

# Table of Contents
- [[Tutorials|Tutorials]]
- [[Local Execution with Apptainer|Local Execution with Apptainer]]
- [[Beyond the Report|Beyond the Report]]
- [[FAQs and Troubleshooting|FAQs and Troubleshooting]]

# Installation Methods
repeat of installation instructions go here!

## Development Version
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

Now, install the `brat` conda environment using the `.yml` file [found here](https://github.com/Comp-Bio-Pipeline-Dev-Team/brat/blob/main/workflow/envs/brat.yml).

```bash
wget https://github.com/Comp-Bio-Pipeline-Dev-Team/brat/blob/main/workflow/envs/brat.yml
conda env create -f brat.yml 
```

To verify the installation run the commands below.

```bash
conda activate brat_v1.0.0
brat --help
```

### **Instructions put together**

```bash
## clone github repo
git clone https://github.com/Comp-Bio-Pipeline-Dev-Team/brat.git

## add brat to global path
## this will need to be repeated every time you want to run brat unless
## added to .bashrc/.zshrc
export PATH=/full/path/to/brat/:$PATH

## install brat conda environment
conda activate
wget https://github.com/Comp-Bio-Pipeline-Dev-Team/brat/blob/main/workflow/envs/brat.yml
conda env create -f brat.yml 

## activate brat and verify installation
conda activate brat_v1.0.0
brat --help
```

### Optional: Install apptainer 

If you would like to run `brat` using singularity images rather than conda environments, you will need to install `apptainer` ([see more information about which to choose here](https://github.com/Comp-Bio-Pipeline-Dev-Team/brat/wiki/Tutorials#deployment-method)). Sadly, `apptainer` installation is only supported for linux ([see workarounds here](https://github.com/Comp-Bio-Pipeline-Dev-Team/brat/wiki/Local-Execution-with-Apptainer)). 

`apptainer` install via `conda` (if supported):

```bash
conda activate brat_v1.0.0
conda install conda-forge::apptainer
```

## From Pre-Compiled Binary (source)
Coming soon!!

## Pip Package (conda)
Coming soon!!
