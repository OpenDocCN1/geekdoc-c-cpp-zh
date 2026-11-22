
![](img/3b0a354c7b79ca72ad906e36596b24ff_135_0.png)

Figure 5-6: Renaming a notebook

At this point, you should see a new file and folder appear in your project's notebooks folder. The geyser.ipynb file is the notebook document. This is just a plaintext JSON file saved with a .ipynb extension. The .ipynb_checkpoints folder contains the geyser-checkpoint.ipynb file, which lets you restore your notebook back to a previous version.

You'll also see the notebook file appear in your dashboard (Figure 5-7). If you click the box next to its name, you'll launch a menu bar with options for working with the file, such as moving, renaming, and deleting it (the "trash can" icon).

![](img/3b0a354c7b79ca72ad906e36596b24ff_135_1.png)

Figure 5-7: The Jupyter dashboard with the file actions menu active

To open the geyser notebook in the future, just click the filename in the dashboard. The "book" icon will turn green to indicate an actively running notebook, and you can use the drop-down menu just above the filename to filter all running notebooks. Note that you can't access notebook files that are outside (above) the root of the directory tree shown in the dashboard. The root directory is the directory from which you started Notebook.

## Adding Text with a Markdown Cell

Now let's provide a descriptive header for the notebook, to let people know what it's about and to cite the source of the geyser data. Click in the first cell, labeled In [ : ], on the left side. Next, on the toolbar, change the cell type from Code to Markdown, as depicted in Figure 5-8.

![](img/3b0a354c7b79ca72ad906e36596b24ff_136_0.png)

Markdown (https://daringfireball.net/projects/markdown/), a superset of the HTML markup language, lets you add explanatory text to your notebook. You can style this text in multiple ways, including text size, bold, italics, and strike-through. You can change colors, use style sheets, make lists, and add hyperlinks. You can even drag and drop images and videos into a Markdown cell.

Some commonly used Markdown styles are listed in Table 5-1. Insert your own text for words in ALL-CAPS. To see additional styles, search for “Markdown cells” at https://jupyter-notebook.readthedocs.io/.

| Style syntax | Description |
| :--- | :--- |
| # YOUR TEXT | Heading size: # (largest) => ###### (smallest) |
| **YOUR TEXT** | Makes text **bold** |
| *YOUR TEXT* | Makes text *italic* |
| ~~YOUR TEXT~~ | Strikes through text |
| - YOUR TEXT | Creates a bulleted list (also accepts + and *) |
| <span style="color:red">YOUR TEXT</span> | Changes text to the specified color (in JupyterLab) |
| [Text](URL) | Inserts a hyperlink to a website URL |
| ![title](FILENAME) ![title](URL) | Inserts an image using a filename or URL address. You can also drag and drop an image into the cell. |

> **NOTE**
> The Heading choice in the style menu has been deprecated and no longer works. Notebook will direct you to the Markdown option for creating headers.

To make a header for your notebook, click in the cell and enter the following:

```
## Old Faithful geyser eruption dataset
### Weisberg (2005) in *Applied Linear Regression*
```

Be sure to include a space after the hash marks. Your cell should look like Figure 5-9.

![](img/3b0a354c7b79ca72ad906e36596b24ff_137_0.png)

Figure 5-9: Creating a header using a Markdown cell

To run the cell, click the Run button on the toolbar or, on your keyboard, press SHIFT-ENTER. Your cell should look like Figure 5-10. Notice that “Applied Linear Regression” is in italics. To go back and edit the cell again, just double-click it.

![](img/3b0a354c7b79ca72ad906e36596b24ff_137_1.png)

Figure 5-10: The formatted header

> **NOTE**
> SHIFT-ENTER executes a cell and advances the cursor to the next cell, creating a new cell if necessary. CTRL-ENTER executes the current cell but does not advance to the next one.

## Adding Code and Making Plots with a Code Cell

Notebook supports in-browser code editing, and it includes features found in Spyder, like automatic syntax highlighting, indentation, and tab completion/introspection. In other words, you can execute code from the browser, and see the output of the computations, including plots and images, in dedicated output cells within the notebook.

To begin coding, click in the new code cell and enter the following:

```
%matplotlib inline
import pandas as pd
```

```
import seaborn as sns
df = sns.load_dataset("geyser") # Times are in minutes.
display(df.head())
df = df.rename(columns={'kind': 'eruption_cycle'})
```

This time, use CTRL-ENTER to run the cell. You may have noticed that this is the opposite of the Jupyter Qt console, in which you execute code by pressing ENTER and add multiple lines without execution using CTRL-ENTER.

To add another cell in a different way, from the menu bar click Insert > Insert Cell Below. Click in this new cell and enter and run the following code to make a “violin plot”:

```
sns.violinplot(x='df.eruption_cycle', y=df.duration, inner=None);
```

The semicolon at the end of the line prevents Notebook from displaying the *textual* information about the plot object. Your notebook should now look like Figure 5-11.

![](img/3b0a354c7b79ca72ad906e36596b24ff_138_0.png)

Figure 5-11: The geyser.ipynb notebook with inline plot

Something important just happened. In the first cell, you imported packages, loaded the seaborn “geysers” dataset as a pandas DataFrame, peeked at the first five lines of the DataFrame (df.head()), and then changed the name of one of the columns to something more meaningful. In the second cell, you plotted the DataFrame.

The key here is that you isolated the (potentially) time-consuming steps of data loading and preparation in their own cell. If you import packages and load the dataset in the first cell (labeled In [1]), you’re then free to “play” with the data in subsequent cells. There’s no reason to wait for data to load with each execution. You saw a similar cellular approach in Spyder (see “Defining Code Cells” on page 81).

Another thing worth noting is that you used a magic command to make Matplotlib plot inside the notebook (you didn’t need to explicitly import the Matplotlib library, because it’s a dependency of seaborn). You can also add simple interactivity to the plot by using %matplotlib notebook, though this can slow down rendering. Magic commands were first introduced in Chapter 3.

To see the list of magics, including cell magics, run %lsmagic in a cell. Cell magics are preceded by two percent signs ( %%).

The plot itself shows that Old Faithful has a short and long eruption cycle. The longer you wait, the longer the eruption tends to last, so as a tourist, your patience is rewarded.

## Working with Output Cells

By default, Notebook shows only the output of the last command in a code cell. Depending on the circumstance, you can get around this by using either the print() or display() functions. In the previous section, we used display() to show the head (first few rows) of the DataFrame. It also works to put multiple commands, separated by commas, on the same line. Alternatively, you can import the IPython InteractiveShell at the start of your notebook and set its interactivity option to “all”:

```
```python
from IPython.core.interactiveshell import InteractiveShell
InteractiveShell.ast_node_interactivity = "all"
```
```

Besides all, other InteractiveShell options include none, last, last_expr, and last_expr_or_assign (where “expr” stands for “expression” and “assign” stands for “assignment”).

For more control over output cells, use the Cell menu (Figure 5-12). The Current Outputs and All Output options let you hide output, clear output, put, or toggle scrolling for a single cell or the entire notebook, respectively.

![](img/3b0a354c7b79ca72ad906e36596b24ff_140_0.png)

Figure 5-12: The Toggle Scrolling option adds a scrollbar to an output cell

The scrolling option is helpful if you're displaying an object that's too large for the output cell. Figure 5-12 displays the full DataFrame in the geyser notebook (using display()), and toggling on the scrollbar allows you to view the last lines of the DataFrame.

## Adding an Image with a Markdown Cell

To finish off the notebook, let's add Jim Peaco's aerial view of Old Faithful, available from the National Park Service image gallery. Insert a new cell and change its type to Markdown. Enter and run the following code, which references the image's web address.

```
![title](https://www.nps.gov/ogallala/GetAsset/393757C9-1D08-B71B-0BEF06BE19C760D40/proxy/hires)
```
