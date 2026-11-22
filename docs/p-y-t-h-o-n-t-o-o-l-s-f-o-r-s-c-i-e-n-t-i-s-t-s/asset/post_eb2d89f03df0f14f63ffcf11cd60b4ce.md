
## Removing Environments

To delete a conda environment, first click the name of the environment that you want to remove and then click the Remove button (with the trash can icon) at the bottom of the Environments tab (Figure 2-14). A pop-up window will then show you the location of the environment and request confirmation.

It's good practice to make an environment file before deleting an environment so that you can restore it if necessary. We go over how to do this in a later section.

Also be aware that environments are folders, and any data that you store in that folder will be deleted when you remove the environment. You should keep data in a separate folder or folders.

## Working with Conda Environments Using the Command Line Interface

You can also work with conda environments in the command line interface, or CLI (pronounced Cli). Advanced users might prefer the control offered by this text-based interface to the point-and-click functionality offered by Navigator.

## Launching the Command Line Interface

To begin in Windows, use the Start menu to launch Anaconda Prompt; in macOS or Linux, open a terminal window. In the CLI, the conda command is the primary interface for managing environments and installations of various packages. Like Navigator, you can use it to do the following:

- Query and search the Anaconda package index and current Anaconda installation
- Create and manage conda environments
- Install and update packages into existing conda environments

As with Navigator, you should start by either creating a new conda environment or activating an existing one. Table 2-1 lists some of the more useful single-line conda commands for working with environments. These commands let you reproduce and augment the functionality in Navigator. You'll need to replace words in all uppercase with a specific name. For example, for ENVNAME, you should substitute the actual name of your environment, such as my_first_env. You can also abbreviate many command options that begin with two dashes (--) to a single dash plus the first letter of the option. In other words, you can use -n instead of --name, and -e instead of --envs. We'll look at these commands in more detail in the sections that follow.

## Table 2-1: Useful conda Commands for Working with Environments

| Command | Description |
|---|---|
| conda help | Display an explanation of conda positional arguments |
| conda info | Verify installations, version numbers, directory locations |
| conda update --name base conda | Update conda to the current version |
| conda create --name ENVNAME python | Create a new environment and install Python |
| conda create --name ENVNAME python=3.x | Create a new environment with a specific Python version |
| conda create --prefix path/ENVNAME | Create a new environment at a named disk location |
| conda activate ENVNAME | Activate the named environment |
| conda activate path\to\environment_dir | Activate an environment at a named disk location |
| conda deactivate | Deactivate the current environment |
| conda list | List all packages and versions in the active environment |
| conda list --name ENVNAME | List all packages and versions in a named environment |
| conda list --revisions | List the versions of an active environment |
| conda install -n ENVNAME --revision REVNUM | Restore an environment to a previous version |
| conda remove --name ENVNAME --all | Delete a deactivated environment |
| conda create --clone ENVNAME --name NEWENV | Make an exact copy of an environment |
| conda env export --name ENVNAME > envname.yml | Export an environment to a readable YAML file |
| conda env create --file ENVNAME.yml | Create an environment from a YAML file |
| conda list --explicit > pkgs.txt | Export environment with exact versions for one OS |
| conda create --name NEWENV --file pkgs.txt | Create environment based on exact package versions |

For a complete list of commands, see the “conda cheat sheet” at https://docs.conda.io/projects/conda/en/4.6.0/_downloads/52a95608c496712674c0c689f0c00ca/conda-cheatsheet.pdf.

NOTE This chapter assumes that you followed the instructions in Chapter 1 for installing Anaconda. Doing so will ensure that Anaconda is correctly added with respect to your PATH, the environment variable that specifies a set of directories where executable programs are located on your computer. This is important for using conda commands in the terminal with macOS and Linux.

## Creating a New Environment

Let's create a new conda environment named `my_second_env`, given that we've already used Navigator to create `my_first_env`. In the Anaconda Prompt window or terminal, enter the following:

```
conda create --name my_second_env python
```

This will create a new environment with the current version of Python. Enter y when asked if you want to proceed (and continue to do this throughout the chapter).

> **NOTE** You can disable the verification prompt by adding the `--yes` or `-y` flag to the end of a command. This is helpful if you are automating processes, but you should avoid it with day-to-day work to lessen the chance of error.

If you want to install a particular version of Python, say 3.9, you can use this command (but don't run it now):

```
conda create --name my_second_env python=3.9
```

This command is subtle. Because we used a single equal sign (=) when assigning the Python version, the result is the latest version in the Python 3.9 tree (such as Python 3.9.4). To get exactly Python 3.9, you must use a double equal sign (==) when assigning the version number.

To install multiple packages when creating an environment, list them after the Python installation (don't do this now, either):

```
conda create --name my_second_env python numpy pandas
```

To activate the new environment, enter the following:

```
conda activate my_second_env
```

Next, let's check that the environment was created and is active:

```
conda env list
```

This will produce the list shown in Figure 2-15. The asterisk (*) marks the active environment. You can also see `my_first_env`, which we created with Navigator in the previous section, as well as environments that I created earlier, some of which we'll use later in this book.

So that you're always cognizant of which environment is active, the command prompt now includes the name of the environment (first line in Figure 2-15).

To see the list of the packages currently installed in the environment, enter `conda list`. This returns the package names, versions, build, and channel information. To see the contents of a `non-active` environment, such as `my_first_env`, use `conda list -n my_first_env`. Remember, `-n` is just shorthand for `--name`.

![](img/3b0a354c7b79ca72ad906e36596b24ff_70_0.png)

Figure 2-15: The output of the conda env list command in the Anaconda Prompt window

## Specifying an Environment's Location

The conda environments that you create are stored by default in the `envs` folder beneath your Anaconda installation. For example, on my Windows machine, the environment we just created is stored at `C:\Users\hanna\anaconda3\envs\my_second_env`. (My wife, Hannah, set up the computer; hence, she's listed as the user.)

It's possible, however, to store the environment elsewhere. This lets you place the conda environment in a project folder and consistently name it something like `conda_env` (Figure 2-16).

![](img/3b0a354c7b79ca72ad906e36596b24ff_70_1.png)

Figure 2-16: An example directory tree for storing a conda environment outside of the default location

To create a conda environment outside of the default `envs` folder, replace the `--name (-n)` flag with `--prefix (-p)`:

```
conda create -p D:\Documents_on_D\anywhere_you_want\a_project\conda_env
```

To activate the environment, run the following:

```
conda activate D:\Documents_on_D\anywhere_you_want\a_project\conda_env
```

Placing your conda environment within a project directory provides several benefits. First, you can immediately determine whether a project uses an isolated environment. Second, it makes your project self-contained, as
