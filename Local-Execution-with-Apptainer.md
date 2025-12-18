You can execute `brat` locally using `apptainer`/`singularity` as a deployment method on macOS and Windows with the virtual machine, [Multipass](https://documentation.ubuntu.com/multipass/stable/).

> [!WARNING]
> **This tutorial contains advanced concepts and may not be suitable for all users!** If this is out of your comfort zone, we recommend running `brat` locally with `conda`. 

# Setting Up Multipass (a step-by-step guide)
This virtual machine is compatible with M-series and Intel-based macs. Windows users will need to install [VirtualBox](https://www.oracle.com/virtualization/technologies/vm/downloads/virtualbox-downloads.html) prior to installing `multipass`. 

## **1. Install Multipass**

Follow the [installation instructions](https://documentation.ubuntu.com/multipass/stable/how-to-guides/install-multipass/) for macOS or Windows. Once finished, check that `multipass` was installed correctly by typing the following in your terminal:

```bash
multipass version
```

## **2. Create an Instance with Ubuntu 24.04** 

Next, create your own [`multipass` instance](https://documentation.ubuntu.com/multipass/stable/how-to-guides/manage-instances/create-an-instance/) for `brat` using Ubuntu 24.04 (noble/LTS). You will also need to set how much of your computer's resources you want to give to the instance, you can do this when you create the instance via the `--cpus`, `--disk`, and `--memory` parameters. 

```bash
multipass launch noble --name run-brat --cpus 4 --disk 10G --memory 8G
```

## **3. If Needed: Customize Instance Resources**

If your instance runs out of space, you can [edit the resources](https://documentation.ubuntu.com/multipass/stable/how-to-guides/manage-instances/modify-an-instance/) allotted to the instance like so:

```bash
## make sure to stop instance if it was running
multipass stop run-brat

## see current resources 
multipass info run-brat

## adjust resources 
multipass set local.run-brat.cpus=5
multipass set local.run-brat.disk=20G
multipass set local.run-brat.memory=15G
``` 

## **4. Mounting Data into the Instance**

You will also need to [share your input data](https://documentation.ubuntu.com/multipass/stable/how-to-guides/manage-instances/share-data-with-an-instance/) with the instance so that it can easily be referenced by `brat`. To do this all in one step, you can put all your input data in the same directory and then share that directory with the instance (i.e. mounting your data).

```bash
## assume all your input files are in /home/my_bulk_seqs/
multipass mount /home/my_bulk_seqs run-brat
```

Then check that your mount was successful:

```bash
## the input data you shared will be listed under Mounts: if successful
multipass info run-brat
```

If you would like to unmount your data run:

```bash
multipass unmount run-brat:/home/my_bulk_seqs
```

## **5. Using the Instance**

Now that your `run-brat` instance has been created with the proper resources and your input data shared, you can start using it! You will first need to actually start your instance:

```bash
multipass start run-brat
```

Once started, you can enter the instance.

```bash
multipass shell run-brat
```

If you would like to exit the instance you can just type `exit`. Even if you've exited your instance, that doesn't mean the instance has stopped running. If you'd like to stop your instance after you've exited:

```bash
multipass stop run-brat
```

## **6. Install `brat` and its Dependencies in Instance**

Let's pretend we just started and entered the `run-brat` instance, you now have a blank Ubuntu Linux image to run your analysis. Since this image is completely separate from everything on your local computer (minus the input data you mounted), you will need to install all required software for `brat`, even if you already have things installed on your local computer!!

> [!IMPORTANT]
> Since the `run-brat` instance is ubuntu linux, everything installed will need to be compatible with ubuntu linux as well!!

**Things that will need to be installed from scratch:**

- [miniforge3](https://github.com/conda-forge/miniforge) (or another conda distribution) 
```bash
## update and install needed packages
sudo apt update && sudo apt install -y wget gzip unzip vim nodejs npm 

## pull miniforge installer
wget "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"

## run miniforge executable script
bash Miniforge3-$(uname)-$(uname -m).sh
```
- [git](https://github.com/git-guides/install-git#install-git-on-linux) (if cloning the repo) 
```bash
## update ubuntu packages 
sudo apt update

## install git
sudo apt install git

## check install
git --version
```
- [apptainer](https://apptainer.org/docs/admin/latest/installation.html#install-ubuntu-packages) (the whole reason why we're doing this)
> [!NOTE]
> If you're having issues with installing `apptainer` this way, it can be [installed via `conda`](https://anaconda.org/channels/conda-forge/packages/apptainer/overview) into the `brat` conda environment! **The 
> `conda` install will only work on linux OS**!
```bash
## update and upgrade system packages
sudo apt update && sudo apt upgrade -y && sudo apt install -y software-properties-common 

## add apptainer ubuntu repo
sudo add-apt-repository -y ppa:apptainer/ppa

## update again
sudo apt update 

## install apptainer
sudo apt install -y apptainer

## check install
apptainer --version 
```
- [brat](https://github.com/Comp-Bio-Pipeline-Dev-Team/brat/wiki/Installation-Methods) (same installation instructions)

## **7. Running `brat` with Apptainer (finally!!)**

as usual, but talk about how you reference the mounted input files 
