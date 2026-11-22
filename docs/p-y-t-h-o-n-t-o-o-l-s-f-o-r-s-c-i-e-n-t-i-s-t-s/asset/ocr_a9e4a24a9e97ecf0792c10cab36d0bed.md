If you play with this example for a few minutes, some issues become apparent. To assign each type of volcano a unique color, you need to create a new column in the DataFrame using the following code:

```
color_lookup = pdk.data_utils.assign_random_colors(df["Type"])
df["color"] = df.apply(lambda row: color_lookup.get(row["Type"]), axis=1)
```

Likewise, if you want a legend, you'll need to use an external library like Matplotlib to make one (search for matplotlib.pyplot.colorbar) and then render it beside your pydeck visualization. Compare the Plotly Express and hvPlot examples, in which both of these tasks were either extremely intuitive or completely automatic.

These issues are partly a function of pydeck's immaturity and might be addressed by the time you read this. However, the current takeaway is that pydeck is best reserved for data analytics use cases with large datasets—and that's where it excels.

With pydeck, you can use Python to access Google Earth Engine (https://earthengine.google.com/), a cloud computing platform for processing satellite imagery and other Earth observation data. Earth Engine hosts a multi-petabyte catalog of geospatial datasets and satellite imagery that includes historical earth images going back more than 40 years. It ingests images on a daily basis, stores them in a public data archive, and then makes them freely available for global-scale data mining by academic, nonprofit, business, and government users.

In addition to allowing access to a large warehouse of geospatial data, Earth Engine provides the computational power, APIs, and other tools needed to analyze the large datasets. According to the website, these tools provide planetary-scale analysis capabilities that allow scientists, researchers, and developers to detect changes, map trends, and quantify differences on the Earth's surface.

The pydeck-earthengine-layer wrapper (https://github.com/UnfoldedInc/earthengine-layers/tree/master/py/) connects pydeck to Google Earth Engine using deck.gl layers for the Earth Engine API (https://earthengine-layers.com/). This makes it possible to visualize enormous geospatial datasets with Python. The pydeck wrapper, released in 2020, can be easily installed through conda-forge. To use it, you'll need to authenticate with an Earth Engine-enabled Google Account (you can sign up at https://earthengine.google.com/new_signup/).

Whereas Earth Engine visualizations are typically raster based, pydeck gives you the ability to mix raster- and vector-based graphics to open up new visualization opportunities. You can add interactivity, such as hover-based tooltips, and you can interpret Earth Engine data as terrain elevations to display them in 3D. You can even upload and manipulate your own datasets using Earth Engine platform (https://earthengine.google.com/platform/).

To help you get started, Earth Engine comes with many prepackaged datasets (https://developers.google.com/earth-engine/datasets/) and example case studies (https://earthengine.google.com/case-studies/). With pydeck and Earth