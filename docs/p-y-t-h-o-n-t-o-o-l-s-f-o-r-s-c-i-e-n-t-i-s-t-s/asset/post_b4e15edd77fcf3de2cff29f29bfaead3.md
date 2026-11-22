
Let's save Table 16-2 as a comma-separated value (.csv) file and use it with seaborn to look at the relationship among deaths, the death rate per 100,000 people, and the fatality rate:

```python
import pandas as pd
import seaborn as sns

sns.set_style('whitegrid')
df = pd.read_csv('johns_hopkins_covid_stats_apr_2021.csv')
scatter = sns.scatterplot(data=df,
                          x='Deaths',
                          y='Deaths/100K Pop1',
                          hue='Country',
                          style='Country',
                          size='Fatality Rate',
                          sizes=(50, 200))

scatter.legend(loc='center right', bbox_to_anchor=(1.4, 0.5), ncol=1);
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_460_0.png)

After importing pandas and seaborn, you set the style of the plot to give it a white background with gridlines. The data, in .csv format, is then loaded as a pandas DataFrame named df. Creating a scatterplot (scatter) takes a single command. The marker color (hue) and shape (style) are based on the country and their size reflects the fatality rate, with a size range of 50 to 200. You finish by creating a legend and calling the plot. Note how, by using the DataFrame column names from Table 16-2, the code is easy to read and understand.

Despite being an abstraction layer on top of Matplotlib, seaborn provides access to underlying Matplotlib objects, so you can still achieve precise control over your plots. Of course, you'll need to know Matplotlib to some degree to tweak the seaborn defaults in this manner.

Seaborn plots are considered more attractive, and thus better for publications and presentations, than those produced by Matplotlib. It's a good choice if all you want are static images made with simpler code and better defaults.

Even if you choose to use Matplotlib instead of the seaborn wrapper, you can still import seaborn and use its themes to improve the visual appearance of your plots. For examples, see https://python-graph-gallery.com/106-seaborn-style-on-matplotlib-plot and https://seaborn.pydata.org/generated/seaborn.set_theme.html#highlight-themes.

## The pandas Plotting API

The pandas library discussed in the previous chapter has its own plotting API. pandas.plot() (https://pandas.pydata.org/pandas-docs/stable/user_guide/visualization.html). This API has emerged as a de facto standard for creating 2D charts because it can use Matplotlib and many other libraries as its plotting backend. This makes it possible to learn one set of plotting commands using pandas and then apply them with a wide range of libraries for static or interactive plots.

Plotting in pandas is arguably the easiest way to create visualizations using Python. It's especially good at quick “throwaway” plots for data exploration. Let's take a look:

```python
import pandas as pd

female_ht_vs_wt = {'height': [137, 152, 168, 183, 198, 213],
                   'weight': [31.2, 42.5, 58.8, 72.3, 85.5, 108.3]}
df = pd.DataFrame(female_ht_vs_wt)
df.plot(kind='scatter', x='weight', y='height')
df.plot.bar(weight='height');
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_461_0.png)

![](img/3b0a354c7b79ca72ad906e36596b24ff_461_1.png)

After importing pandas and making a Python dictionary of some measurements of female height versus weight, we turn the dictionary into a pandas DataFrame. The last two lines of code can then immediately build two plots! What could be easier?

The plots are very plain and lack any kind of interactivity, but never fear, pandas plays well with the other plotting libraries. With little effort, you can switch to an alternative plotting tool for additional functionality. By changing the plotting backend for pandas to HoloViews, a library we'll discuss shortly, you can produce an interactive plot that lets you zoom, pan, save, and hover the cursor over points to see their values. Here's an example of the code and its results:

```python
import pandas as pd

pd.options.plotting.backend = 'holoviews'

female_ht_vs_wt = {'height': [137, 152, 168, 183, 196, 213],
                   'weight': [31.2, 45.2, 58.8, 72.3, 84.5, 108.3]}

df = pd.DataFrame(female_ht_vs_wt)
df.plot(kind='scatter', x='weight', y='height')
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_462_0.png)

Note that, despite changing the plotting library, you didn't need to change a single line of the original plotting code. To see some other drop-in replacements for the Pandas .plot() API, see https://pyviz.org/high-level/index.html#pandas-plot-api/.

## Altair

Altair is an open source statistical visualization library in Python that's closely aligned with pandas DataFrames. It's popular with people looking for a quick way to visualize small datasets.

Altair handles a lot of plotting details automatically, letting you focus on what you want to do rather than the button-pushing “how to do it” part. Much like the female height-versus-weight example in the previous section, you only need to link your data columns to encoding channels, such as the x- and y-axes, to make a plot. But this ease of use comes with a few downsides. The plots are not as customizable as those made in Matplotlib, and there's no 3D plotting capability.

On the other hand, all Altair plots can be made interactive, meaning that you can zoom, pan, highlight plot regions, update linked charts with the selected data, enable tooltips that let you hover the cursor over points for detailed information, and so on. Altair visualizations require a JavaScript frontend to display charts and so should be used with Jupyter notebooks or an integrated development environment (IDE) with notebook support.

Unlike Matplotlib and other imperative plotting libraries that build plots step by step with no intermediate stages, Altair is declarative by nature, and generates a plot object, in JSON format, from which the plot can be reconstituted. JSON, short for JavaScript Object Notation, is a file and data interchange format that uses human-readable text to store and transmit data objects. Thus, Altair does not produce plots consisting of pixels, but plots consisting of data plus a visualization specification.

Because declarative plotting objects store your data and associated metadata, it's easy to manipulate the data during the plot render command or visualize it alongside or overlaid with other data. It can also result in very large visualization file sizes or entire datasets stored in your Jupyter notebook. Although there are some workarounds to help you manage memory and performance issues, the library's documentation recommends plotting no more than 5,000 rows of data (see https://altair-viz.github.io/user_guide/faq.html#altair-faq-large-notebook/).

Another drawback of using JSON is that it can be hacked if used with untrusted services or untrusted browsers. This can make the hosting web application vulnerable to a variety of attacks.

## Bokeh

Bokeh is an open source visualization library that supports the creation of interactive, web-ready plots from very large or streaming datasets. Bokeh (pronounced "BO-kay") takes plots defined using Python and automatically renders them in a web browser using HTML and JavaScript, the dominant programming languages used for interactive web pages. It's one of the better-maintained and supported libraries and comes preinstalled with Anaconda.

Bokeh can output JSON objects, HTML documents, or interactive web applications. It has a three-level interface that provides increasing control over plots, from the simple and quick to the painstakingly detailed. However, unlike Matplotlib, Bokeh does not have high-level methods for some common diagrams such as pie charts, donut charts, or histograms. This requires extra work and the use of additional libraries such as NumPy. Support for 3D plotting is also limited. Thus, from a practical standpoint, Bokeh's native API is mainly useful for publishing plots as part of a web app or HTML/JavaScript-based report, or for when you need to generate highly interactive plots or dashboards.

Bokeh works well in Jupyter notebooks and lets you use themes, for which you stipulate up front how you want your plots to look, such as font sizes, axis ticks, legends, and so on. Plots also come with a toolbar (Figure 16-4) for interactivity, including zooming, panning, and saving.

- Use the pan tool to move the graph within your plot.
- Use the box zoom tool to zoom into an area of your plot.
- Use the wheel zoom tool to zoom in and out with a mouse wheel.
- Use the save tool to export the current view of your plot as a PNG file.
- Use the reset tool to return your view to the plot's default settings.
- Use the help symbol to learn more about the tools available in Bokeh.

Figure 16-4: The Bokeh plot toolbar (courtesy of https://bokeh.org/)

Finally, if you want to keep your data in pandas, you can use a library called Pandas-Bokeh (https://github.com/PatrikHlobil/Pandas-Bokeh/), which consumes pandas data objects directly and renders them using Bokeh. This results in a higher-level, easier-to-use interface than Bokeh alone. Other high-level APIs built on Bokeh include HoloViews, hvPlot, and Chartify for plotting, and Panel for creating dashboards. We’ll look at most of these later in the chapter.

## Plotly

Plotly is an open source web-based toolkit for making interactive, publication-quality graphics. It’s similar to Bokeh in that it builds interactive plots, generating the required JavaScript from Python. And like Bokeh and Matplotlib, Plotly is a core Python library on which multiple higher-level libraries are built.

Plotly graphs are stored in the JSON data format. This makes them portable and readable using scripts of other programming languages such as R, Julia, MATLAB, and more. Its web-based visualizations can be displayed in Jupyter notebooks, saved as standalone HTML files, or incorporated into web applications. Because Plotly uses JSON, it suffers similar memory and security issues as Altair (see “Altair” on page 429).

Unlike Matplotlib and seaborn, Plotly is focused on creating dynamic, interactive graphics in Python for embedding in web apps. You can create basic plots as well as more unique contour plots, dendrograms, and 3D charts (Figure 16-5).
