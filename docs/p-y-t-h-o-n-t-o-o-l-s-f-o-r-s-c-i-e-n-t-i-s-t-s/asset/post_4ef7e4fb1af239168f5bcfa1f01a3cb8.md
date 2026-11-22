
separately from other packages and avoid conflicts. You can perform either a minimal install of Spyder or a full install that includes all of Spyder's optional dependencies for full functionality.

Let's use the command line to create the dedicated environment and perform a full install, adding packages like NumPy, pandas, and so on:

```
conda create -n spyder_env spyder numpy scipy pandas matplotlib sympy cython
```

From now on, you will start Spyder from this dedicated environment. To allow the Spyder package in `spyder_env` to import and use packages in another environment, you must install the lightweight `spyder-kernels` package into the other environment, using either Navigator or conda. For example, we have not installed Spyder in `my_second_env`, created in Chapter 2. To use Spyder there, activate that environment and run the install like this:

```
conda activate my_second_env
conda install spyder-kernels
```

Now, you can point your Spyder application, running in `spyder_env`, to the interpreter in `my_second_env` so that it can find and use the packages installed in `my_second_env`.

To change the Python interpreter in Spyder, click the name of the current environment in the Status bar (see Figure 4-4) and then select Change default environment in Preferences (you can also use the “wrench” icon in the main toolbar). From the Preferences dialog, select Python interpreter and then click the radio button next to Use the following Python interpreter (Figure 4-5). Choose the environment from the drop-down list or use the text box (or the Select file icon to the right of the text box) to provide the path to the Python interpreter that you want to use.

![](img/3b0a354c7b79ca72ad906e36596b24ff_100_0.png)

Figure 4-5: Changing the Python interpreter using the Preferences dialog

Click OK to change the interpreter and then click Consoles ▶ Restart kernel on the top toolbar for the changes to take effect. The environment name on the Status bar should change from spyder_env to my_second_env (Figure 4-6). Now, Spyder can find and import packages from the selected environment, no matter the location of the Spyder package.

![](img/3b0a354c7b79ca72ad906e36596b24ff_101_0.png)

Figure 4-6: The Spyder Status bar showing the name of the source environment for the Python interpreter

Note that if you change the interpreter to an environment that does not have either the Spyder or spyder-kernels package installed, you’ll get an error message in the console when you try to restart it. Likewise, if you try to start a new console, you’ll get the informative message shown in Figure 4-7.

![](img/3b0a354c7b79ca72ad906e36596b24ff_101_1.png)

Figure 4-7: Starting a new console in an environment without the spyder-kernels package produces a useful error message.

As you can imagine, using the modular approach with multiple environments can become tedious, and you can lose track of which environment you’re working in. Some of Spyder’s functionality, like the Variable Explorer, might not work correctly for specific data types. And if you need to lock down a specific version of Spyder in a particular project, you could end up having to run multiple Spyder installations anyway so that other projects use the most current version.

For more details on the modular approach, see the Spyder development team’s guide for working with environments and packages at https://github.com/spyder-ide/spyder/wiki/Working-with-packages-and-environments-in-Spyder/.

## Using Project Files and Folders

Spyder lets you create special project files to store everything you do. These help you to stay organized and let you reload projects later to seamlessly continue your work. Projects are managed (opened, closed, created, and so on) using the Projects menu on Spyder’s top toolbar.

### Creating a Project in a New Directory

To create a new project file as a new directory, on the top toolbar, click **Projects > New Project**. This opens the Create New Project dialog shown in Figure 4-8. Name the new project _my_spyder_proj_, choose a disk location, and then click **Create**.

![](img/3b0a354c7b79ca72ad906e36596b24ff_102_0.png)

Figure 4-8: The Create New Project dialog

This creates the directory structure shown in Figure 4-9. In addition to the folders shown, Spyder will create eight files to help it manage your project.

![](img/3b0a354c7b79ca72ad906e36596b24ff_102_1.png)

Figure 4-9: The initial directory structure after creating a new project with Spyder

To keep your project organized, you can add additional folders to _my_spyder_proj_. Ideally, these will use standardized names that are clear and concise so that you can easily work among projects and share them with others. Let’s do this now as an example. If you already have your own system, feel free to use that.

In Spyder’s File Explorer pane, right-click _my_spyder_proj_ and then select **New > Folder** from the pop-up menu. Add the folders shown below the existing _.spyproject_ folder, as shown in Figure 4-10.

![](img/3b0a354c7b79ca72ad906e36596b24ff_103_0.png)

Figure 4-10: The new project folders displayed in the File Explorer pane

In the naming format shown, `code` is for your Python code; `data` is for data files such as Excel spreadsheets, `.csv` files, images, and so on; `documents` is for text documents, such as reports; `output` is for things like figures and tables that your code produces; and `misc` is for everything else.

To make your project truly self-contained, I recommend including your conda environment, with its list of Python packages, in the project folder. To do this, create the Spyder project in an existing directory, as described in the next section.

### Creating a Project in an Existing Directory

There are times when you'll want to create your Spyder project in an *existing* directory. A good example of this is when you want to include your conda environment in the project so that this important folder is bundled together with your other project files, allowing you to easily share or archive the project.

When stored in a Spyder project, the environment folder should be named something like `env` or `conda_env`. If you're working multiple projects, you'll want to append a project name—abbreviated if long—such as `env_PROJ_NAME`. This way, you can identify the correct Spyder installation when launching from the Windows **Start** menu. Recall that creating an environment outside of the default `pkgs` folder has some minor drawbacks, so you'll want to review “Specifying an Environment’s Location” on page 37 before committing.

To include the conda environment folder in your Spyder project, we'll create both the project and environment folders using the command line. Let's name the project folder `spyder_proj_w_env` and use conda to simultaneously create both folders. In this example, I'm placing it under my `C:\Users\hanna` folder in Windows, but you can put it anywhere you want.

> **NOTE** The subsequent instructions follow the naive approach, described in “Using Spyder with Environments and Packages,” earlier in this chapter. If you’re using the modular approach, you only need to install the spyder-kernels package in your project’s conda environment. After that, start Spyder from its own dedicated environment and then change its Python interpreter to your project’s conda environment.

To begin, if Spyder is currently running, use File > Quit on the top toolbar to exit it. Next, open Anaconda Prompt (in Windows) or a terminal (in macOS and Linux) and enter the following:

```
conda create -p C:\Users\hanna\spyder_proj_w_env\conda_env python=3.9 spyder=5.0.3
```

Remember, -p is short for --prefix, which lets you include a directory path. We've also installed Python and Spyder at the same time, specifying the version number as recommended. This represents a minimal installation of Spyder. To install all of Spyder's optional dependencies for full functionality, you can append these package names after Spyder in the previous command. (I've omitted version names for brevity):

```
numpy scipy pandas matplotlib sympy cython
```

Now, activate the new environment and start Spyder by entering the following two lines, substituting the path to your environment:

```
conda activate C:\Users\hanna\spyder_proj_w_env\conda_env
spyder
```

At this point, you can create a new project by selecting Projects > New Project from Spyder's top toolbar. Only this time, select Existing directory, leave the project name blank, and set the location to the path to the new project folder, spyder_proj_w_env, as shown in Figure 4-11.

![](img/3b0a354c7b79ca72ad906e36596b24ff_104_0.png)

Figure 4-11: Creating a new Spyder project using an existing directory

You can now add the additional folders for code, data, and so on, as we did in the previous section. At this point, you'll have a self-contained project (Figure 4-12).
