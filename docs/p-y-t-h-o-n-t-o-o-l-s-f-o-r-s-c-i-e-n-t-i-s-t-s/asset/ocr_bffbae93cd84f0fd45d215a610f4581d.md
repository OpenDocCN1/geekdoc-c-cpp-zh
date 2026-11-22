To make the directories for the project, open Anaconda Prompt (in Windows) or a terminal (in macOS or Linux) and enter the following (using your own directory path):

```
mkdir C:\Users\hanna\my_nb_proj
mkdir C:\Users\hanna\my_nb_proj\notebooks
mkdir C:\Users\hanna\my_nb_proj\data
```

This makes a my_nb_proj directory with notebooks and data subdirectories. Next, create a conda environment named my_nb_proj_env in the project directory, activate it, and install some libraries (substitute your own path where needed):

```
conda create --prefix C:\Users\hanna\my_nb_proj\my_nb_proj_env
conda activate C:\Users\hanna\my_nb_proj\my_nb_proj_env
conda install ipykernel pandas seaborn
```

As described previously, the ipykernel package lets you use the Jupyter Notebook application in the base environment. The pandas package is Python’s primary data analysis library, and seaborn is a plotting library that includes some useful datasets. (We look at these libraries in more detail later in the book.)

At this point, your project directory structure should look like Figure 5-3. Of course, with a real project, you might include additional folders for specific types of data, non-notebook scripts, miscellaneous items, and more.

![](bbox=[0.24, 0.5, 0.46, 0.62])

Figure 5-3: Directory structure for my_nb_proj

Jupyter Notebook likes to save to its current directory. The first time you save a file, it’s easiest if you start Notebook from within that folder. Afterward, you can launch Notebook from anywhere and still access the file. To launch Notebook in your new notebooks folder, first activate the base environment (where Jupyter Notebook is installed), and then use the cd command to change directories:

```
conda activate base
cd C:\Users\hanna\my_nb_proj\notebooks
```

Because this folder is already in my user directory, I could have also used the relative path:

```
cd my_nb_proj\notebooks
```