Now, Notebook can find this extension and display it on the nbextensions tab on the Dashboard page. Make sure that you install RISE in the conda environment in which you installed Notebook.

# Creating a Slideshow

Let's create a new notebook that we can use to demonstrate slideshow capabilities. Because we're saving a new file, we'll launch Notebook from the notebooks folder, created previously.

Activate the base environment (where Jupyter Notebook is installed). Next, use the cd command and your personal path to open your notebooks directory and then start Notebook:

```
```
conda activate base
cd C:\Users\Hanna\my_nb_proj\notebooks
jupyter notebook
```
```

When the Notebook dashboard opens in your browser, click the New button at the upper right of the Files tab to open a drop-down menu (Figure 5-4). To activate the kernel in your my_nb_proj environment, select Python [conda env:my_nb_proj_env] from the list. Remember, this lets us start Notebook from the base environment and then work in another environment.

When the blank notebook appears, click Untitled near the top of the window, rename the new notebook slideshow and save it. You should also see the new RISE icon on the far-right side of the toolbar (Figure 5-35).

![](bbox=[0.24, 0.52, 0.9, 0.59])

Figure 5-35: The RISE icon at the end of the toolbar

From the top menu, click View > Cell Toolbar > Slideshow. The first empty cell in your notebook should now include a drop-down menu for selecting the slide type, as illustrated in Figure 5-36.

![](bbox=[0.24, 0.73, 0.82, 0.8])

Figure 5-36: An empty notebook cell in slideshow mode. Note the menu for selecting the slide type on the right.

This menu gives you the six options, described in Table 5-4. The most used are Slide, Skip, and Notes.