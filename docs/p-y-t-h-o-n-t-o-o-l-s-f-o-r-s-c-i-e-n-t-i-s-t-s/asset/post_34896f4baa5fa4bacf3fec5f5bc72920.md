
A slider bar by itself isn’t much use, but with the interactive class, you have access to the slider value, in this case through the .value attribute. In a new cell, run this code:

```
print(f"Slider value = {slider.value}")
```

This should produce the following output:

```
Slider value = 0
```

## Handling Events

A user interacting with a widget creates an event. For example, a click event occurs when you press a button widget. When you handle an event, you tell your program what to do with the results. This usually involves writing an “event handler” function.

To capture output and ensure that it’s displayed, you must send it to an Output widget or put the information you want to display into an HTML widget. Let’s look at an output example.

Insert a new cell at the bottom of your widgets notebook and then run the following:

```
import ipywidgets as widgets
from IPython.display import clear_output

button1 = widgets.Button(description='Python')
button2 = widgets.Button(description='Go')
button3 = widgets.Button(description='Rust')

output = widgets.Output()

print("Pick your favorite language:")
display(button1, button2, button3, output)

def event_handler(button):
    with output:
        clear_output()
        print("Your favorite language is {}.".format(button.description))

button1.on_click(event_handler)
button2.on_click(event_handler)
button3.on_click(event_handler)
```

This produces the output in Figure 5-23. Clicking a button prints out the button’s description (name).

![](img/3b0a354c7b79ca72ad906e36596b24ff_154_0.png)

Figure 5-23: Handling a button click event

Each time you click a button, the output will hang around in the output cell, so import the clear_output() method from IPython. This method will let you start fresh each time a button is clicked. Next, make three button widgets and an output widget to display the results.

To handle the button click event, define a function called event_handler() that takes a button object as an argument. Using the output widget, first clear the display to remove the output of any previous button clicks, and then print the name of the clicked button. Finally, for each button, use the Button widget's on_click() method and pass it the event handler function. This binds the function to the button click event.

## Customizing Widgets

The widgets provided by ipywidgets are attractive out of the box, but you can modify them if you want. The widget Layout attribute gives you control over things like the widget size, borders, alignment, and position. You can also arrange widgets in gridded patterns.

In the events-handling code example from the previous section, add the following line above the button1 variable assignment and change the button code, as indicated here:

```
layout = widgets.Layout(width='300px', height='50px', border='solid 2px')
button1 = widgets.Button(description='Python', layout=layout)
```

Run the cell and you should get the output shown in Figure 5-24. As you might have guessed, px stands for pixel.

![](img/3b0a354c7b79ca72ad906e36596b24ff_154_1.png)

Figure 5-24: The new layout for the Python button (button1)

Conveniently, many widgets let you use predefined styles. In the previous example, change the button1 assignment as follows and then run the cell:

```
button1 = widgets.Button(description='Python', button_style='danger')
```

The Python button should turn red. Other predefined button style choices are primary (blue), success (green), info (teal), and warning (orange).

If you need even more control, the style attribute exposes non-layout-related styling attributes of widgets. The properties of this attribute are widget-specific; you can list them by using the keys property. For example, for button1 in the previous example, you would run button1.style.keys.

Suppose that you want the Python button to be pink, a color not available in the predefined styles. In this case, you'd first change button1 back to its original style and then set its background color using the style attribute:

```
button1 = widgets.Button(description='Python')
button1.style.button_color = 'pink'
```

These examples are just a small taste of what you can do. To see more options, visit the documentation at https://ipywidgets.readthedocs.io/en/latest/examples/Widget%20Styling.html.

## Embedding Widgets in Other Formats

The Notebook menu bar provides a Widgets option for embedding interactive widgets into static web pages, Sphinx documentation (the familiar “Read the Docs” web pages), and HTML-converted notebooks on the nbviewer web app. Following are the menu items:

- **Save Notebook Widget State** Saves with the current widget state as metadata, allowing the notebook file to be rendered with rendered widgets.
- **Clear Notebook Widget State** Deletes the saved state (you'll need to restart the kernel).
- **Download Widget State** Triggers the downloading of a JSON file containing the serialized state of all the widget models currently in use.
- **Embed Widgets** Provides a dialog containing an HTML page, which embeds the current widgets. To support custom widgets, it uses the RequireJS embedder.

To learn more about embedding, visit https://ipywidgets.readthedocs.io/en/latest/embedding.html#.

## Sharing Notebooks

Scientific work is rarely done in isolation. You'll need a way to share your notebooks. In some cases, you'll want to share an executable version; for example, for coworkers who will run and modify the notebook (think coders). In other cases, you'll want to share a static copy of an executed notebook that contains all the generated plots and outputs (think non-coders). This latter group might include stakeholders who don't want to install Notebook, deal with its data or package dependencies, or wait for long-running notebooks to complete.

Notebooks are saved in JSON format and need to be rendered to be readable. In the following sections, we'll talk about some of the methods for downloading and sharing notebooks.

## Checking and Running Notebooks with the Kernel Menu

A problem with notebooks is that cells can be run out of order, they can be deleted, and there's no guarantee that the correct execution order is easily repeatable. And as we saw in previous chapters on the Jupyter Qt console and Spyder, imports and variable assignments that are resident in memory can cause confusion and unintended consequences.

Consequently, before sharing your work, it is strongly recommended that you click Restart & Run All from the Kernel menu (Figure 5-25). If errors occur, fix the first one, repeat the command, and move to the next.

![](img/3b0a354c7b79ca72ad906e36596b24ff_156_0.png)

Figure 5-25: The Notebook Kernel menu

Another useful menu item is Interrupt. This is handy for long-running notebooks, in the event that you forgot to change a parameter or you recognize some error in the code or input.

## Downloading Notebooks

Notebooks are automatically saved as interactive *.ipynb files. You can email these directly to a colleague who uses Notebook. Alternatively, the File ▶ Download as command lets you save your notebook in many different formats (Figure 5-26). Some of these formats, like PDF via LaTeX, require certain packages be installed (if they're not, don't worry, you'll get an error message informing you of what's needed). Among the more important formats are HTML and Python.

![](img/3b0a354c7b79ca72ad906e36596b24ff_157_0.png)

Figure 5-26: The Notebook File menu

The Python option saves your notebook as a text file with a .py extension in your downloads folder. You can then run this file as a Python script in a console or an IDE like Spyder. Markdown cells, cell numbers, and other non-code material is commented out by using the # symbol.

For example, if you downloaded the geyser notebook from the previous section using Python (.py), you'll get the following script:

```
#!/usr/bin/env python
# coding: utf-8

# # Old Faithful geyser eruption dataset
# ### (Weisberg (2005) in "Applied Linear Regression*")

# In[1]:
get_ipython().run_line_magic('matplotlib', 'inline')
import pandas as pd
import seaborn as sns

df = sns.load_dataset('geyser') # Times are in minutes.
display(df.head())
df = df.rename(columns={'kind': 'eruption_cycle'})

# In[2]:
sns.violinplot(x=df.eruption_cycle, y=df.duration, inner=None);

# ![title](https://www.nps.gov/npgallery/GetAsset/39375C9-1D08-871B-0EF60E81E9C76D40/proxy/hires)
```

If you open this geyser.py file in Spyder and run it, you'll see the tabular DataFrame output and the violin plot, but not the header or the image of Old Faithful.
