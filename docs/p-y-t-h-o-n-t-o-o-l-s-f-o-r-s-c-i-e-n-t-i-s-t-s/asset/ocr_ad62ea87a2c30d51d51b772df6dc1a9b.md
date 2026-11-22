# Table 16-4: Python's Most Important Dashboarding Libraries

| Library | Description | Website |
| :--- | :--- | :--- |
| Plotly Dash | Advanced production-grade/enterprise dashboards | https://plotly.com/dash/ |
| Streamlit | Fast and easy web apps from multiple plotting libraries | https://streamlit.io/ |
| Voilà | Jupyter notebook rendering as stand-alone web apps | https://voila.readthedocs.io/ |
| Panel | Interactive web apps with nearly any library | https://panel.holoviz.org/ |
| Bokeh | Web interactivity with large or streaming datasets | https://bokeh.org/ |

Before we take a quick look at these four tools, note that it’s possible to do some aspects of dashboarding in other libraries. The plotting stalwart Matplotlib supports several GUI toolkit interfaces, such as Qt, that can generate native applications you can use as an alternative to a web-based dashboard. Whereas several libraries make use of JavaScript to help build dashboards, Bokey (https://bokeh-py.readthedocs.io/) lets you build them using pure Python. You can use ipywidgets with Jupyter Notebook to build a dashboard, but you need to use a separate deployable server, like Voilà, to share it. For more insight, PyViz hosts a page on dashboarding that includes blog posts, links to comparison articles, and lists of alternative or supporting tools. You can find it at https://pyviz.org/dashboarding/.

**NOTE** Bokeh, which we looked at previously, includes a widget and app library and a server for both plots and dashboards. It also supports live streaming of large datasets. However, if you intend to develop complex data visuals with Bokeh, you’ll need some knowledge of JavaScript. Panel is built on Bokeh, just as seaborn is built on Matplotlib, and in the same way provides a higher-level toolkit to make dashboarding easier. It also supports multiple plotting libraries in addition to Bokeh.

# Dash

Dash is an open source Python framework developed by Plotly as a complete solution for deploying web analytic applications. Dash is built on Plotly.js, React.js, and Flask (a low-level framework for building web apps from the ground up). Dash apps are rendered in a web browser deployed to servers and shared through a URL. This makes Dash platform agnostic and mobile ready. In 2020, Plotly released JupyterDash (https://github.com/plotly/jupyter-dash/), a new library designed for building Dash apps from Jupyter environments.

With Dash, it’s possible to build a responsive, custom interface with pure Python in just a few hours. Responsive, by the way, means that the web page will render well on a variety of devices and screen sizes. Dash uses simple patterns to abstract away much of the dashboard-building process,