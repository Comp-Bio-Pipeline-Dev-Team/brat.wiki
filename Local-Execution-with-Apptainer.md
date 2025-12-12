You can execute `brat` locally using `apptainer`/`singularity` as a deployment method on macOS ([Multipass](https://documentation.ubuntu.com/multipass/stable/)) and Windows ([WSL](https://learn.microsoft.com/en-us/windows/wsl/about)). 

> [!NOTE]
> `multipass` can also be installed on Windows if you would like to use it instead of WSL!

# macOS - Multipass
Works with M-series or Intel-based macs. 

**1. install multipass (and check install)**

Follow the [installation instructions](https://documentation.ubuntu.com/multipass/stable/how-to-guides/install-multipass/) for macOS. 
Once finished, check that `multipass` was installed correctly by typing the following in your terminal:

```bash
multipass version
```

**2. create an instance with ubuntu 24.04** 

Next, create your own [`multipass` instance](https://documentation.ubuntu.com/multipass/stable/how-to-guides/manage-instances/create-an-instance/) for `brat` using Ubuntu 24.04 (noble/LTS). You will also need to set how much of your computer's resources you want to give to the instance, you can do this when you create the instance via the `--cpus`, `--disk`, and `--memory` parameters. 

```bash
multipass launch noble --name run-brat --cpus 4 --disk 10G --memory 8G
```

**3. customize instance resources (this is very important since the instance could run out of space!!)**



**4. mounting your data into the instance (and checking that its mounted)**

**5. starting and using the instance (also include how to exit and stop instances)**

**6. install `brat` and dependencies into instance**

**7. running `brat`**

# Windows - WSL (Windows Subsystem Linux)


