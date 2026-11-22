
other tools to help you plot large datasets—say, in a scattergram—by handling the common over-posting of points problem, where the density of the distributed points is obscured (Figure 16-15).

![](img/3b0a354c7b79ca72ad906e36596b24ff_475_0.png)

Figure 16-15: Datashader (right) handles over-posted points well (courtesy https://holoviews.org/).

In another example, imagine that you're using Bokeh to copy your data directly into the browser so that a user can interact with the data even without a live Python process running. If the dataset contains millions or billions of samples, you'll run up against the limitations of the web browser. But with Datashader, you can prerender this huge dataset into a fixed-size raster image that captures the data's distribution. Bokeh's interactive plot can then dynamically re-render these images when zooming and panning, making it easier to work with the huge dataset in the web browser (Figure 16-16).

![](img/3b0a354c7b79ca72ad906e36596b24ff_475_1.png)

Figure 16-16: Generating interactive Datashader-based plots using HoloViews + Bokeh (courtesy of https://datashader.org/)

You can see a fantastic instance of Datashader in action in the “gerrymandering” example at https://examples.pyviz.org/. Working in concert with HoloViews and multiple plotting libraries, Datashader produces a map of Houston's population, color-coded by ethnicity, that turns plotting into fine art, with a gorgeous watercolor-like rendering that has to be seen in color to be appreciated.

For a nice example of using Datashader with statistical plots, see https://holoviews.org/user_guide/Large_Data.html. Peter Wang, co-creator of Datashader, gives an easily digestible video overview of the library at https://www.youtube.com/watch?v=J3C2ruxMwV/.

In all of these examples, be aware that you'll lose some interactivity with Datashader. You'll still be able to zoom and pan, but mouseover events and the like will no longer work without special support, because the browser doesn't hold all of your datapoints ready for inspection. In return, you'll be able to visualize millions of datapoints without watching your computer grind to a halt.

## Mayavi and ParaView

A common scientific practice is to visualize point clouds, such as those you might find in a Light Detection and Ranging (LIDAR) scan. General-purpose workhorse libraries like Matplotlib are capable of performing this task to a certain degree, but performance deteriorates quickly when interactively visualizing point clouds and other 3D plots. Matplotlib, for example, will be slow and might even crash your computer if you try to interact with a large number of samples. Even if the 3D representations successfully render, they won't look very nice, and you'll probably have trouble understanding what you see.

Datashader can help with this, but for graphics-intensive 3D and 4D visualizations such as those used for physical processes, you need a dedicated library like Mayavi (pronounced Ma-ya-vee) that can handle *physically situated* regular and irregularly gridded data. This discriminates Mayavi from Datashader somewhat, as the latter is focused more on visualizations of information in *arbitrary spaces*, not necessarily the three-dimensional physical world.

Mayavi is an open source, general-purpose, cross-platform tool for 3D scientific data visualization. It's been designed with scripting and extensibility in mind from the ground up. You can import Mayavi2 into a Python script and use it as a simple plotting library like Matplotlib. It also provides an application (Figure 16-17) that is usable by itself.

Mayavi2 is written in Python, uses powerful Visualization Toolkit (VTK) libraries, and provides a GUI via Tkinter. It's cross-platform and runs on any platform where both Python and VTK are available (almost any Unix, macOS, or Windows systems). To a limited extent, you can use Mayavi in Jupyter notebooks. To see some examples of Mayavi2 plots, visit the gallery at https://docs.enthought.com/mayavi/mayavi/auto/examples.html.

![](img/3b0a354c7b79ca72ad906e36596b24ff_477_0.png)

Figure 16-7. Mayavi2 application for 3D visualization. Note the Python console in the lower-right corner.

An alternative to Mayavi2 is ParaView (Figure 16-18). Although designed for 3D, it does 2D as well, is very interactive, and has a Python scripting interface.

![](img/3b0a354c7b79ca72ad906e36596b24ff_477_1.png)

Figure 16-8: ParaView application for 3D visualization. Note the Python console in the lower-left corner.

ParaView was developed by Sandia National Laboratories, whereas Mayavi is a product of Enthought, whose Canopy distribution is a direct competitor of Anaconda.

## Dashboards

A dashboard is a type of easy-to-read interactive GUI, often presented in real time. Dashboards are usually displayed on a single web page linked to a database, which allows the displayed information to be constantly updated. Example scientific dashboards include weather stations, earthquake monitoring, and spacecraft tracking (Figure 16-19).

![](img/3b0a354c7b79ca72ad906e36596b24ff_478_0.png)

Figure 16-9: NASA spacecraft tracking dashboard (courtesy of https://www.nasa.gov).

Dashboards can really open up the usability and interactivity of your data, especially for nontechnical users. They also make the data accessible from anywhere, as long as you have an internet connection. This can be important when collaborating with external parties or providing results to scattered stakeholders.

Dashboards need to perform multiple tasks like analyzing and visualizing data, listening for and accepting user requests, and returning web pages via a web server. You can cobble together different libraries to handle these, or you can just use a dedicated dashboarding library.

Python supports higher-level web-based dashboarding with five main libraries: Dash, Streamlit, Voila, Panel, and Bokeh (Table 16-4). These libraries let you create dashboards with pure Python, so you don’t have to learn the underlying enabling languages like JavaScript and HTML. We looked at Bokeh earlier, so here we’ll focus on the other four.

### Table 16-4: Python's Most Important Dashboarding Libraries

| Library | Description | Website |
| :--- | :--- | :--- |
| Plotly Dash | Advanced production-grade/enterprise dashboards | https://plotly.com/dash/ |
| Streamlit | Fast and easy web apps from multiple plotting libraries | https://streamlit.io/ |
| Voilà | Jupyter notebook rendering as stand-alone web apps | https://voila.readthedocs.io/ |
| Panel | Interactive web apps with nearly any library | https://panel.holoviz.org/ |
| Bokeh | Web interactivity with large or streaming datasets | https://bokeh.org/ |

Before we take a quick look at these four tools, note that it’s possible to do some aspects of dashboarding in other libraries. The plotting stalwart Matplotlib supports several GUI toolkit interfaces, such as Qt, that can generate native applications you can use as an alternative to a web-based dashboard. Whereas several libraries make use of JavaScript to help build dashboards, Bokeh (https://bokeh-py.readthedocs.io/) lets you build them using pure Python. You can use ipywidgets with Jupyter Notebook to build a dashboard, but you need to use a separate deployable server, like Voilà, to share it. For more insight, PyViz hosts a page on dashboarding that includes blog posts, links to comparison articles, and lists of alternative or supporting tools. You can find it at https://pyviz.org/dashboarding/.

**NOTE** Bokeh, which we looked at previously, includes a widget and app library and a server for both plots and dashboards. It also supports live streaming of large datasets. However, if you intend to develop complex data visuals with Bokeh, you’ll need some knowledge of JavaScript. Panel is built on Bokeh, just as seaborn is built on Matplotlib, and in the same way provides a higher-level toolkit to make dashboarding easier. It also supports multiple plotting libraries in addition to Bokeh.

## Dash

Dash is an open source Python framework developed by Plotly as a complete solution for deploying web analytic applications. Dash is built on Plotly.js, React.js, and Flask (a low-level framework for building web apps from the ground up). Dash apps are rendered in a web browser deployed to servers and shared through a URL. This makes Dash platform agnostic and mobile ready. In 2020, Plotly released JupyterDash (https://github.com/plotly/jupyter-dash/), a new library designed for building Dash apps from Jupyter environments.

With Dash, it’s possible to build a responsive, custom interface with pure Python in just a few hours. Responsive, by the way, means that the web page will render well on a variety of devices and screen sizes. Dash uses simple patterns to abstract away much of the dashboard-building process,
