| Jupyter Notebook | Export to HTML | Native GUI app, OS-specific/locally run | Stand-alone dashboard/web app |
| :--- | :--- | :--- | :--- |
| Matplotlib* | | Matplotlib* | |
| Mayavi** | | Mayavi, ParaView | |
| Altair | | | |
| Plotly | | | Dash |
| Bokeh | | | Bokeh |
| HoloViews | | | Panel |
| | | | Streamlit |
| | | | Voila |

*Including libraries based on Matplotlib (seaborn, pandas, and so on) **with limitations

Figure 16-23: The InfoVis and SciVis libraries versus publishing format

The dashboarding libraries are displayed so that the simplest, least flexible ones are shifted to the left and the more powerful and customizable are shifted to the right. Voilà, for example, works only with Jupyter Notebook, whereas Dash can produce enterprise-level visualizations. Bokeh operates over WebSockets, a library for maintaining a persistent connection between a client and server, allowing for constantly connected sessions that you can easily use for multiple back-and-forth interactions.

# Versatility

Sometimes organically and sometimes by design, plotting libraries grow into “families” of a sort (Figure 16-24). The Plotly family, for example, has Plotly Express for quick and simple plotting, and Dash for dashboarding. In similar fashion, HoloViews has hvPlot and Panel, and pandas and seaborn make plotting with Matplotlib as easy as possible. With a truly versatile family, you can quickly produce plots using simple syntax, drop down into the core library to add sophisticated elements, and seamlessly share the result as a dashboard on the web.

Even though it’s possible to mix and match these to a point, having to learn the syntax for multiple libraries is not very appealing. Both Plotly and HoloViews give you full built-in soup-to-nuts functionality, but that doesn’t mean you’re limited to just two options. The Matplotlib family can “adopt” a dashboarding library, such as Streamlit, Panel, or Voilà, whereas Charify, Pandas-Bokeh, and hvPlot can serve as an “easy” option for Bokeh.