![](bbox=[0.24, 0.06, 0.44, 0.22])

Figure 4-10: The new project folders displayed in the File Explorer pane

In the naming format shown, `code` is for your Python code; `data` is for data files such as Excel spreadsheets, `.csv` files, images, and so on; `documents` is for text documents, such as reports; `output` is for things like figures and tables that your code produces; and `misc` is for everything else.

To make your project truly self-contained, I recommend including your conda environment, with its list of Python packages, in the project folder. To do this, create the Spyder project in an existing directory, as described in the next section.

# Creating a Project in an Existing Directory

There are times when you'll want to create your Spyder project in an *existing* directory. A good example of this is when you want to include your conda environment in the project so that this important folder is bundled together with your other project files, allowing you to easily share or archive the project.

When stored in a Spyder project, the environment folder should be named something like `env` or `conda_env`. If you're working multiple projects, you'll want to append a project name—abbreviated if long—such as `env_PROJ_NAME`. This way, you can identify the correct Spyder installation when launching from the Windows **Start** menu. Recall that creating an environment outside of the default `pkgst` folder has some minor drawbacks, so you'll want to review “Specifying an Environment’s Location” on page 37 before committing.

To include the conda environment folder in your Spyder project, we'll create both the project and environment folders using the command line. Let's name the project folder `spyder_proj_w_env` and use conda to simultaneously create both folders. In this example, I'm placing it under my `C:\Users\hanna` folder in Windows, but you can put it anywhere you want.

> **NOTE** The subsequent instructions follow the naive approach, described in “Using Spyder with Environments and Packages,” earlier in this chapter. If you’re using the modular approach, you only need to install the spyder-kernels package in your project’s conda environment. After that, start Spyder from its own dedicated environment and then change its Python interpreter to your project’s conda environment.