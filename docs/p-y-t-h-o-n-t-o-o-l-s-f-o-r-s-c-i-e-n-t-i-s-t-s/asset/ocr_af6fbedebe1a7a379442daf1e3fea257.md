LaTeX, or Python file open. Each listed section is hyperlinked to the actual section within the document. You can number headings, collapse sections, and navigate into the file.

The tool uses the headings from your Markdown cells to generate the table of contents. The Toggle Auto-Numbering option, visible when you have a file open, will go through a notebook and number the sections and subsections as designated by the headings. This lets you move big sections around without having to go through the document and renumber them.

The extensions manager helps you to manage any third-party extensions you have installed. We'll talk more about extensions later.

The left sidebar is collapsible. Just click the icon for the active panel or select View > Show Left Sidebar from the menu bar to toggle it off.

# Creating a New Notebook

Let's make a new Jupyter notebook in the notebooks folder to hold our globular cluster code and output. In the file manager view, also called the left sidebar, navigate to the folder and open it. Then, in the Notebook section in the Launcher pane, find and click the tile labeled Python[conda env:my_jlab_proj_env](if the tile labels are truncated, hover your cursor over the tile to see the complete name). This opens a new untitled notebook that uses the kernel in the specified environment (Figure 6-6).

![](bbox=[0.22, 0.46, 0.89, 0.64])

Figure 6-6: A new untitled notebook in the JupyterLab work area

(Note that the tab for the notebook is marked with a colored top border (blue by default). The work area permits only one current activity, and this lets you know which tab is active.

If you read Chapter 5, you probably recognize the notebook interface, though there are a few changes relative to classic Notebook. The icons and menu choices along the top of the cell (the toolbar beneath the Untitled.ipynb tab), are more streamlined and simplified, and they share functionality with the more fully featured menu bar that runs along the top of the interface. Take a moment to hover over the toolbar icons, and then click the main menu items such as File, Edit, and Run to see the available options. These should be familiar to you from Chapter 5.