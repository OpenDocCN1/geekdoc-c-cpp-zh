
conda create --prefix C:\Users\hanna\my_jlab_proj\my_jlab_proj_env
conda activate C:\Users\hanna\my_jlab_proj\my_jlab_proj_env
conda install ipykernel matplotlib

As described previously, the ipykernel package lets you use a single JupyterLab application installed in the base environment. The Matplotlib package is Python’s primary plotting library. It includes the NumPy (Numerical Python) package as a dependency. We explore these libraries in more detail in later chapters of this book.

At this point, your project directory structure should look like Figure 6-2. Of course, with a real project, you might include additional folders for specific types of data, non-notebook scripts, miscellaneous items, and more.

![](img/3b0a354c7b79ca72ad906e36596b24ff_178_0.png)

Figure 6-2: Directory structure for my_jlab_proj

To launch JupyterLab, first return to the base environment:

```
conda deactivate
```

Then, enter the following:

```
jupyter lab
```

## The JupyterLab Interface

When you launch JupyterLab, a new tab should appear in your browser with a file manager along the left side and a Launcher tab in the main work area (Figure 6-3). If for some reason you don’t see the Launcher pane, on the menu bar at the top, select File > New Launcher.

The default view in Figure 6-3 is just a starting point. Indeed, JupyterLab’s building blocks are so flexible and customizable that there’s no such thing as a standard view, though there are some common features.

JupyterLab sessions reside in a workspace that contains the state of JupyterLab; that is, the files that are currently open, the layout of the application areas and tabs, and so on. The workspace consists of a main work area, or Launcher pane, containing tabs of documents and activities; a menu bar, and a collapsible left sidebar. The left sidebar contains a file browser and icons for the list of open tabs and running kernels and terminals, a table of contents, and an extensions manager.

![](img/3b0a354c7b79ca72ad906e36596b24ff_179_0.png)

Figure 6-3: The JupyterLab workspace with major components labeled

Within the Launcher pane, you'll see sections for Notebooks and Consoles. Within them are tiles for kernels in your various conda environments (your view will differ from Figure 6-3, as I've set up some environments on my own). You'll also see an Other section from within which you can open a terminal, text file, Markdown file, Python file, or a contextual help page.

## The Menu Bar

The menu bar at the top of JupyterLab (Figure 6-3) offers top-level menus that expose available actions along with their keyboard shortcuts. These are specific to which tab is active in the main work area; unavailable actions will be visible but grayed out (half intensity). For convenience, some actions are duplicated in the left sidebar. Following are the default menus:

- **File** Actions related to files and folders, including shutting down and logging off
- **Edit** Actions related to editing documents and working with notebook cells
- **View** Actions to alter JupyterLab's appearance and open the Command Palette
- **Run** Actions for running code in notebooks and consoles
- **Kernel** Actions for managing kernels
- **Tabs** Actions for working with tabs, plus a listing of open tabs
- **Settings** Settings for themes, languages, key maps, font sizes, and more
- **Help** Links for JupyterLab help, plus a launcher for Classic Jupyter Notebook

JupyterLab extensions can also create new top-level menus in the menu bar. These will be specific to the extension.

## The Left Sidebar

The left sidebar provides access to commonly used tabs, such as a file browser, a list of open tabs and running terminals and kernels, a table-of-contents generator, and a manager for third-party extensions, as illustrated in Figure 6-4.

![](img/3b0a354c7b79ca72ad906e36596b24ff_180_0.png)

Figure 6-4: The left sidebar with the file browser active

When you close a notebook, code console, or terminal, the underlying kernel or terminal running on the server continues to run. This enables you to perform long-running actions and return later. The Running panel (Figure 6-5) lets you re-open the document linked to a given terminal or kernel. You can also shut down any open kernels or terminals.

![](img/3b0a354c7b79ca72ad906e36596b24ff_180_1.png)

Figure 6-5: The Running Terminals and Kernels panel

The table-of-contents extension, now built in to JupyterLab, makes it easy to see and navigate the structure of a document. The table is automatically generated in the left sidebar when you have a notebook, Markdown, LaTeX, or Python file open. Each listed section is hyperlinked to the actual section within the document. You can number headings, collapse sections, and navigate into the file.

The tool uses the headings from your Markdown cells to generate the table of contents. The Toggle Auto-Numbering option, visible when you have a file open, will go through a notebook and number the sections and subsections as designated by the headings. This lets you move big sections around without having to go through the document and renumber them.

The extensions manager helps you to manage any third-party extensions you have installed. We'll talk more about extensions later.

The left sidebar is collapsible. Just click the icon for the active panel or select View > Show Left Sidebar from the menu bar to toggle it off.

## Creating a New Notebook

Let's make a new Jupyter notebook in the notebooks folder to hold our globular cluster code and output. In the file manager view, also called the left sidebar, navigate to the folder and open it. Then, in the Notebook section in the Launcher pane, find and click the tile labeled Python[conda env:my_jlab_proj_env](if the tile labels are truncated, hover your cursor over the tile to see the complete name). This opens a new untitled notebook that uses the kernel in the specified environment (Figure 6-6).

![](img/3b0a354c7b79ca72ad906e36596b24ff_181_0.png)

Figure 6-6: A new untitled notebook in the JupyterLab work area

(Note that the tab for the notebook is marked with a colored top border (blue by default). The work area permits only one current activity, and this lets you know which tab is active.

If you read Chapter 5, you probably recognize the notebook interface, though there are a few changes relative to classic Notebook. The icons and menu choices along the top of the cell (the toolbar beneath the Untitled.ipynb tab), are more streamlined and simplified, and they share functionality with the more fully featured menu bar that runs along the top of the interface. Take a moment to hover over the toolbar icons, and then click the main menu items such as File, Edit, and Run to see the available options. These should be familiar to you from Chapter 5.

## Naming the Notebook

Now, let's rename the notebook. You can do this in one of several ways. You can use **File ▸ Rename Notebook** from the main menu. Alternatively, you can open contextual menus by right-clicking the **Untitled.ipynb** tab or by right-clicking the filename in the file browser and selecting **Rename** (Figure 6-7).

![](img/3b0a354c7b79ca72ad906e36596b24ff_182_0.png)

Figure 6-7. The file browser's contextual menu for working with files

> **NOTE** JupyterLab comes with a lot of convenient contextual menus. Just about anything that's clickable, including the blank area under notebook cells, has a menu available.

Use the context menu shown in Figure 6-7 to name the notebook **globular.ipynb**. The notebook tab name should also change.

## Using Markdown Cells

To make a descriptive header, click in the first cell and use the toolbar at the top of the notebook (Figure 6-8) to change the cell type from **Code** to **Markdown**.

![](img/3b0a354c7b79ca72ad906e36596b24ff_182_1.png)

Figure 6-8. The Notebook toolbar

Now, enter the following and press CTRL-ENTER to run the cell:

```
# Simulate a Globular Star Cluster with Matplotlib
```
