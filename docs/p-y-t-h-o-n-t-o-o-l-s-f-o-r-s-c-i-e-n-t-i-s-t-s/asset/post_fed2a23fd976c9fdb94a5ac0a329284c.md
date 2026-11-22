
![](img/3b0a354c7b79ca72ad906e36596b24ff_513_0.png)

Figure 17-12: The KeplerGL interface for customizing maps works in JupyterLab (courtesy of KeplerGL)

With the KeplerGL GUI running in Jupyter, you can eschew Python completely. You can drag and drop a data file into the browser, visualize it with different map layers, explore it by filtering and aggregating it, and eventually export the final visualization as a static map or an animated video. The website will walk you through the map-making workflow (https://docs.kepler.gl/docs/user-guides/b-kepler-gl-workflow/) and show you how to use the GUI friendly menus (Figure 17-13).

![](img/3b0a354c7b79ca72ad906e36596b24ff_513_1.png)

Figure 17-13: A KeplerGL interface menu for selecting a map layer type (courtesy of KeplerGL)

KeplerGL provides a set of Mapbox basemaps for backgrounds including ones for land, water, roads, building footprints, 3D buildings, and labels. You have to register with Mapbox, and the free plan comes with 50,000 map downloads per month, sufficient for most small applications. You’re also restricted to using data in CSV, GeoJSON, pandas DataFrame, or GeoPandas GeoDataFrame formats, which rules out live streaming.

Setting up and using KeplerGL is a little more involved than other geo-spatial libraries. It works in JupyterLab and (currently) must be installed using Python’s standard package manager (pip) rather than with conda or conda-forge.

## pydeck

The pydeck graphics library is a set of Python bindings, optimized for a Jupyter Notebook environment, for making spatial visualizations using deck.gl.

As mentioned in the previous section, deck.gl is a WebGL-powered framework for visually exploring large datasets using a layered approach.

The pydeck library grants you access to the full deck.gl layer catalog in Python. You can create beautiful deck.gl maps (Figure 17-14) without using a lot of JavaScript, and you can embed these maps in a Jupyter notebook or export them to a stand-alone HTML file. The library has been designed to work in tandem with popular JavaScript base map providers, especially Mapbox, but other map tile solutions, like OpenStreetMap, may come with different levels of compatibility.

![](img/3b0a354c7b79ca72ad906e36596b24ff_514_0.png)

Figure 17-14: Personal injury road accidents in Great Britain (https://pydeck.gl/gallery/hexagon_layer.html)

Pydeck supports large-scale updates, such as color changes or data modification, to hundreds of thousands of visualized data points in 2D and 3D. And, like ipyleaflet, there’s support for two-way communication, by which data selected in a visualization can be passed back to the Jupyter Notebook kernel. For example, you can pass geometry data loaded into a map from a government source into a pandas DataFrame.

Let's visit our volcano database yet again. The following code snippet, entered in a Jupyter notebook, loads the data as a pandas DataFrame and then produces a global map zoomed-in on the Horn of Africa:

```python
import pandas as pd
import pydeck as pdk

f = "https://raw.githubusercontent.com/plotly/datasets/master/volcano_db.csv"
df = pd.read_csv(f, encoding="iso-8859-1")
layer = pdk.Layer("ScatterplotLayer",
                  df,
                  get_position=['Longitude', 'Latitude'],
                  auto_highlight=True,
                  get_radius=10_000,
                  radius_min_pixels=1,
                  radius_max_pixels=10_000,
                  get_fill_color=[255, 255, 255],
                  pickable=True)
view_state = pdk.ViewState(longitude=42.59, latitude=11.82,
                           zoom=5, min_zoom=1, max_zoom=8,
                           pitch=0, bearing=0)
r = pdk.Deck(layers=[layer],
             initial_view_state=view_state)
r.to_html("scatterplot_layer.html")
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_515_0.png)

After importing the libraries and reading the CSV file in as a DataFrame, you call pydeck's Layer method and choose a scatterplot layer ①. In the process you also make the points 10 km in radius, color them white, and make them "pickable" so that you can hover the cursor over each point to see the associated data in the DataFrame (as shown on the map for the "Dama Ali" volcano).

Next, you need to set the view_state, which tells pydeck where to center the map, how far in to zoom, and the pitch and bearing ②. These last two let you produce a tilted view, like the one in Figure 17-14. You end by telling pydeck how to render the map and save it as an HTML file ③.

If you play with this example for a few minutes, some issues become apparent. To assign each type of volcano a unique color, you need to create a new column in the DataFrame using the following code:

```python
color_lookup = pdk.data_utils.assign_random_colors(df["Type"])
df["color"] = df.apply(lambda row: color_lookup.get(row["Type"]), axis=1)
```

Likewise, if you want a legend, you'll need to use an external library like Matplotlib to make one (search for matplotlib.pyplot.colorbar) and then render it beside your pydeck visualization. Compare the Plotly Express and hvPlot examples, in which both of these tasks were either extremely intuitive or completely automatic.

These issues are partly a function of pydeck's immaturity and might be addressed by the time you read this. However, the current takeaway is that pydeck is best reserved for data analytics use cases with large datasets—and that's where it excels.

With pydeck, you can use Python to access Google Earth Engine (https://earthengine.google.com/), a cloud computing platform for processing satellite imagery and other Earth observation data. Earth Engine hosts a multi-petabyte catalog of geospatial datasets and satellite imagery that includes historical earth images going back more than 40 years. It ingests images on a daily basis, stores them in a public data archive, and then makes them freely available for global-scale data mining by academic, nonprofit, business, and government users.

In addition to allowing access to a large warehouse of geospatial data, Earth Engine provides the computational power, APIs, and other tools needed to analyze the large datasets. According to the website, these tools provide planetary-scale analysis capabilities that allow scientists, researchers, and developers to detect changes, map trends, and quantify differences on the Earth's surface.

The pydeck-earthengine-layer wrapper (https://github.com/UnfoldedInc/earthengine-layers/tree/master/py/) connects pydeck to Google Earth Engine using deck.gl layers for the Earth Engine API (https://earthengine-layers.com/). This makes it possible to visualize enormous geospatial datasets with Python. The pydeck wrapper, released in 2020, can be easily installed through conda-forge. To use it, you'll need to authenticate with an Earth Engine-enabled Google Account (you can sign up at https://earthengine.google.com/new_signup/).

Whereas Earth Engine visualizations are typically raster based, pydeck gives you the ability to mix raster- and vector-based graphics to open up new visualization opportunities. You can add interactivity, such as hover-based tooltips, and you can interpret Earth Engine data as terrain elevations to display them in 3D. You can even upload and manipulate your own datasets using Earth Engine platform (https://earthengine.google.com/platform/).

To help you get started, Earth Engine comes with many prepackaged datasets (https://developers.google.com/earth-engine/datasets/) and example case studies (https://earthengine.google.com/case-studies/). With pydeck and Earth Engine, you can monitor rainfall and floods, vegetation changes, forest fires and deforestation, urban sprawl, and more, without the need to download thousands of satellite images to your computer.

If you expect to work regularly with “planetary scale” datasets, pydeck is a great solution. It’s also easier to install than KeplerGL because you can use conda-forge. Though it can’t compete with Plotly Express or hvPlot for making quick and simple plots on smaller datasets, that gap should start to close as the product matures.

## Bokeh

Bokeh, introduced in Chapter 16, is one of the major plotting libraries for Python. Like the Matplotlib and Plotly libraries, it comes with its own geo-spatial capabilities (https://docs.bokeh.org/en/latest/docs/user_guide/geo.html).

Bokeh can accept geospatial data from multiple sources, including GeoPandas and GeoJSON. It can also consume XYZ tile services which use the Web Mercator projection. With the gmap() method you can plot glyphs over a Google Map, though you must pass the method a Google API Key, and any use of Bokeh with Google Maps must be within Google’s Terms of Service.

Although Bokeh lets you reproduce geospatial capabilities available in other libraries, such as choropleths, heatmaps, map tiles, and so on, you might find the process more difficult. A common user complaint is that the documentation and learning resources are limited. Beginners can also struggle with the “mid-level” API that is not exactly difficult, but it’s not exactly easy, either. This can be mitigated somewhat by using a high-level API like hvPlot that uses Bokeh as its plotting backend.

## Choosing a GeoVis Library

At this point, you’ve probably concluded that choosing any kind of visualization library in Python is like shopping for a new car. You’ll never get all the features you want in one place, and for every really useful feature there’s an offsetting limitation that forces to compromise.

There is hope, however: thanks to “bridging” libraries like Contextily, IPYMPL, hvPlot, and others, the lines between geospatial plotting libraries are becoming increasingly blurred. In addition, most libraries can work with GeoPandas, Python’s workhorse for parsing geospatial data, and libraries like Datashader can help with plotting large datasets.

Nevertheless, there are still some important differences that can inform your decision of which library, or libraries, to use. As noted in the previous chapter, maturity can be a discriminating factor among plotting libraries. Figure 17-15 shows the age of the various GeoVis libraries as of the year 2022. This plot is at the same scale as Figure 16-26, and if you compare the two, you’ll see that even the oldest GeoVis libraries are less than half the age of the oldest InfoVis and SciVis library.
