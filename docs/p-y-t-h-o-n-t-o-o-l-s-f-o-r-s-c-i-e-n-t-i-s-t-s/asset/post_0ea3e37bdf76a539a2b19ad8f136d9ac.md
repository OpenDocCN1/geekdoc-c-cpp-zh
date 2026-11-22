
## Managing Packages

After you create an environment, you can use the Environments tab to see which packages are installed, check for available packages, find a specific package and install it, and update and remove packages.

### Finding and Installing Packages

To find an installed package, activate the environment you want to search by clicking its name (see Figure 2-3). If the list of installed packages in the pane on the right is long and you don't want to scroll, start typing the name of the package in the Search Packages box. This will reduce the number of packages displayed until only the package you want remains.

To find a package that is not installed, change the selection of packages displayed in the right pane by clicking the drop-down menu above it and selecting Not installed (see Figure 2-5).

![](img/3b0a354c7b79ca72ad906e36596b24ff_60_0.png)

Figure 2-5: The list of available but uninstalled packages on the Navigator Environments tab

As shown in the lower left of Figure 2-5, there are currently 8,601 packages automatically available after you create the new environment (this number may change over time, so the one you see might be different). To see more packages, you can add a channel using the Channels button on the Environments tab.

Click **Channels** to open a dialog (Figure 2-6). Then, enter **conda-forge** for access to the conda-forge community channel. This channel is made up of thousands of contributors who provide packages for a wide range of software (for more information, see https://conda-forge.org/docs/user/introduction.html/).

![](img/3b0a354c7b79ca72ad906e36596b24ff_61_0.png)

Figure 2-6: Adding conda-forge using the Channels dialog

Press ENTER and then click the **Update channels** button to add conda-forge (Figure 2-7).

![](img/3b0a354c7b79ca72ad906e36596b24ff_61_1.png)

Figure 2-7: Updating channels with the Channels dialog

The pane on the right side of the Environments tab should now refresh to show that you have tens of thousands of packages available. You can remove channels by clicking the corresponding trash cans in the dialog (see Figure 2-7).

NOTE If a package you want isn't available from Anaconda, you can try installing it from the Python Package Index (PyPI.org/) using pip, which conda installs by default in conda environments (see the “Conda and PIP” sidebar on page 24).

Remember that we wanted to add NumPy and pandas. Because NumPy is a requirement for pandas, it’s included in the pandas dependencies list. Consequently, you need to install only pandas. Enter pandas in the search box at the top of the right pane (Figure 2-8). Then, click the checkbox next to the pandas package and click Apply at the lower right. To install multiple packages at the same time, click each of the corresponding checkboxes prior to clicking Apply.

![](img/3b0a354c7b79ca72ad906e36596b24ff_62_0.png)

Figure 2-8: Finding and installing the pandas package on the Environments tab

A new dialog opens and, after a few moments, displays a list of packages on which pandas is dependent (Figure 2-9). As you can see, NumPy is among them. Click the Apply button to complete the installation of pandas.

If you switch to the Installed list, the number of installed packages will have increased, and the list will include both pandas and NumPy. Be aware that you might need to clear the Search Packages box to see the full list.

![](img/3b0a354c7b79ca72ad906e36596b24ff_63_0.png)

Figure 2-9: The list of packages to be installed including dependencies

You might notice that some of the major libraries appear to be duplicated in the Not installed list. For example, you can choose between “matplotlib” and “matplotlib-base”. (Figure 2-10). The “base” options tend to be lighter versions for when a package, like Matplotlib, is used by other packages as a dependency. As a result, it might not be fully functional; thus, you should not install this “base” version when installing packages like Matplotlib or NumPy. This way, you can be sure that everything will work with no surprises.

![](img/3b0a354c7b79ca72ad906e36596b24ff_63_1.png)

Figure 2-10: There are two choices for the matplotlib library in the list of uninstalled packages.

### Updating and Removing Packages

Over time, newer versions of installed packages may become available. To check for these, select the Updatable filter at the top of the right pane of the Environments tab (Figure 2-11). The list you see might not exactly match the one shown.

| Name | Description | Version |
|---|---|---|
| ca-certificates | Certificates for use with other packages. | 2020.12.5 |
| python | General purpose programming language | 3.8.10 |
| python_abi | | 3.8 |
| setuptools | Download, build, install, upgrade, and uninstall python packages | 49.6.0 |
| tbb | High level abstract threading library | 2021.2.0 |

Figure 2-11: The right pane of the Environments tab, showing installed packages with available updates

In this example, Python is out of date, so let's update it to the current version. If your version is already current, try updating another package in the Updatable list. First, click the checkbox next to Python and then, from the pop-up menu, select Mark for update (Figure 2-12).

| Name | Description | Version |
|---|---|---|
| ca-certificates | Certificates for use with other packages. | 2020.12.5 |
| python | General purpose programming language | 3.8.10 |
| python_abi | | 3.8 |
| setuptools | Download, build, install, upgrade, and uninstall python packages | 49.6.0 |
| tbb | High level abstract threading library | 2021.2.0 |

Figure 2-12: Click a package checkbox to open the menu for updating and removing packages.

Click the Apply button at the lower right. This will open the Update Packages window, showing you which packages will be modified and which will be installed (Figure 2-13).

| Name | Unlink | Link | Channel | Action |
|---|---|---|---|---|
| tzdata | - | 2021a | conda-forge | Installed |
| wincretstore | 0.2 | 0.2 | conda-forge | Modified |
| *wheel | 0.36.2 | 0.36.2 | conda-forge | Modified |
| *six | 1.16.0 | 1.16.0 | conda-forge | Modified |
| *setuptools | 49.6.0 | 49.6.0 | conda-forge | Modified |
| *pytz | 2021.1 | 2021.1 | conda-forge | Modified |

Figure 2-13: The Update Packages window for updating Python

Click Apply to continue. After a few minutes, Python will vanish from the Updatable list. Change the filter to Installed and you will see that the version of Python has changed. The Python version in the base (root) environment has not changed since all the changes you are making to the active conda environment only, which is my_first_env.

You should be careful about updating packages for no reason, as other packages may be dependent on an older version. In the event you do break your environment in this way, it's not the end of the world; you can restore it using an environment file, which we'll discuss later in this chapter.

If you want to install a specific version of a package, click the checkbox by the installed package name and use the menu in Figure 2-12. Click Mark for specific version installation and then select the version number from the pop-up window that appears. Click Apply to launch the installation. If the list of updatable packages is long and you don't want to click each checkbox, you can use the command line for efficiency. On the Environments tab, click the triangular arrow beside the active environment's name (see Figure 2-3). Then, select Open Terminal and enter the following:

```
conda update --all
```

You'll be shown a list of packages to be updated and asked to proceed or not. Later in this chapter, when we look at the command line interface, we'll talk about this command in more detail. We'll also discuss ways to lock or freeze a package so that it doesn't update.

To remove a package from an environment, click its checkbox, select the Mark for removal option (see Figure 2-12), and then click Apply. This will remove the package, including its dependencies. That last part is important. If you remove pandas from my_first_env, you will also remove NumPy! To prevent this, you need to explicitly install NumPy before installing pandas.

### Duplicating Environments

The Clone and Import buttons at the bottom of the Environments pane (Figure 2-14) let you make an exact copy of an environment and create a new environment from a specifications file, respectively. To clone an environment, you first must activate that environment by clicking its name. When using Import, you'll be prompted to name the new environment and point to a specifications file. We'll look at creating a new environment from a file in more depth in the section “Duplicating and Sharing Environments” on page 44.

![](img/3b0a354c7b79ca72ad906e36596b24ff_66_0.png)

Figure 2-14: Buttons along the bottom of the middle pane of the Environments tab help you to manage conda environments.

### Backing Up Environments

In newer releases of Anaconda Navigator, you might see a Backup button beside the Import button. This button lets you back up your environments to the cloud and import them back. You can use this to checkpoint your work, keep a copy for disaster recovery, or migrate from machine to machine. You’ll need to have an Anaconda Nucleus account. For details, visit https://www.anaconda.com/blog/keeping-your-conda-environments-safe-and-secure-with-your-anaconda-nucleus-account/.
