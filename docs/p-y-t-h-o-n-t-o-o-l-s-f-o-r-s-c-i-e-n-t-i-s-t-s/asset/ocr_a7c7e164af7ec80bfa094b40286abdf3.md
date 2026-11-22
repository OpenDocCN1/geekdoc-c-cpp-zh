# Opening Multiple Notebooks

One advantage of JupyterLab is that it lets you work on multiple Notebook projects at once. Let’s assume that you want to make an edit to the `geyser.ipynb` file that you made in Chapter 5. With JupyterLab, you can navigate to the notebook in the file manager and double-click it to open a new tab (Figure 6-13).

![](bbox=[0.229, 0.19, 0.89, 0.27])

Figure 6-13: Two notebooks open in the same browser window

You now have two notebooks open in the same browser window, and they use different kernels, as indicated in the upper-right corner of each notebook.

# Saving the Workspace

Documents within a workspace, such as Jupyter notebooks and text files, can be saved using standard commands like CTRL-S, File ▶ Save Notebook, and so forth. In addition, the *layout* of your workspace (that is, the tabs you have open, their arrangement, and their content) can be saved as a `*.jupyterlab-workspace` file.

If you plan on using your current layout multiple times, or if you plan on multiple project-dependent layouts, you’ll want to give each workspace a unique name. To store this layout file in your project folder, go to the JupyterLab file browser and ensure that you’re in the `my_jlab_proj` folder. Next, use the New Folder icon (a folder with a “+” in it) to create a folder named *workspaces* (Figure 6-14). Now open this folder.

![](bbox=[0.229, 0.625, 0.45, 0.805])

Figure 6-14: Adding the workspaces folder

To preserve the current state of JupyterLab, on the menu bar, select File ▶ Save Current Workspace As. A pop-up window will ask you for a name, in the following format: