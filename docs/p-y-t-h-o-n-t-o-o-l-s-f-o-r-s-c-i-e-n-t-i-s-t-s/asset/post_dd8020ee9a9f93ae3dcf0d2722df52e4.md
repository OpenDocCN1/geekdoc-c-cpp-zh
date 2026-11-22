
![](img/3b0a354c7b79ca72ad906e36596b24ff_518_0.png)

### Figure 17-15: The relative ages of the GeoVis libraries

Still, the volume of discussion around mature and widely used libraries such as GeoPandas, folium, and Plotly means you’ll find abundant material on how to use them. They will be more battle-tested, and you’re unlikely to be the first person to encounter a frustrating bug or show-stopping limitation. At the same time, some younger libraries have “old bones.” For example, geoplot is built on Cartopy, and GeoViews is built on HoloViews and Cartopy, both of which have 10 times the number of users of GeoViews itself. Whether a library is mature and well used depends to some degree on the libraries on which it is built.

To further discriminate among libraries, let’s focus on strongpoints. This book assumes that most scientists will want to abstract away as much programming as possible and learn only one API. To this end, the shaded cells in Figure 17-16 indicate an out-of-the-box distinguishing feature of a library, based on a combination of factors such as the developer’s claims, online tutorials and reviews, and my own personal experience. The darker the shade the better, and qualifying factors are annotated. Lack of shading does not necessarily mean a feature is absent from a library but that 1) it’s subordinate to what you can find in competing libraries, or 2) it requires the use of additional libraries for implementation.

| Library | Age | Ease of use | Interactivity | MapTile | CRS accuracy | Large data |
|---|---|---|---|---|---|---|
| GeoPandas | | Mature | Mature users | | | |
| Cartopy | | Matplotlib users | | | | |
| geoplot | | Matplotlib users | | | | |
| Plotly | | Plotly Express | | | | |
| folium/pyleaflet | | folium | | | | |
| GeoViews | | hvPlot | | | | |
| Matplotlib | | Includes a GUI | | | | |
| pydeck | | | Earth Engine | | | |
| Bokeh | | | | | | |

### Figure 17-16: Strongpoints (shaded with qualifiers) of important Python geospatial libraries

As an example, one of Cartopy's main selling points is its powerful projection system, permitting highly accurate mapping together with the ability to perform complex data transformations between reference systems. This doesn't mean the other libraries will plot New York City in the middle of the Atlantic, it just means that they are subordinate to Cartopy, and libraries built on it, when it comes to handling projections. So, if this capability is very important to you, Cartopy, geoplot, and GeoViews should be on your radar.

The folium and ipyleaflet libraries come with a large selection of easily accessible map tiles. GeoPandas provides access to these through the Contextily library. Although this isn't a high hurdle to clear, it does break the premise of science first, programming second.

If you expect to do a lot of remote sensing work, the pydeck library comes with an easy connection to Google Earth Engine with its petabytes of satellite imagery.

When it comes to ease of use, Plotly Express and folium can't be beat. They represent plotting “sweet spots” that do many things well, as long as you're not using huge datasets. To appreciate this, try to reproduce the Plotly Express map in Figure 17-7 with other libraries and the same amount of code, as shown on page 467.

If you're already a seaborn and Matplotlib user, you should find GeoPandas, Cartopy, and geoplot somewhat intuitive. GeoViews suffers from limited documentation, but you can use hvPlot, also part of the HoloViz family, as an easy-to-use “Plotly Express-like” plotting option (see “GeoViews: The HoloViz Approach” on page 476).

GeoViews appears to check all the boxes to some degree. It's a single, do-it-all, cradle-to-grave library that, as part of the unified HoloViz family, may position you well for the future. First released in 2016, GeoViews has time to grow its popularity and, hopefully, its supporting documentation.

In terms of data size, most libraries have no trouble plotting hundreds of thousands of points, but many begin to choke on larger datasets. This can be mitigated somewhat with Datashader. Though not a geospatial library per se, it's a must-have library for scientists who deal with really large geospatial datasets. It breaks the visualization process into multiple steps and runs in parallel to quickly create displays for large datasets. Likewise, pydeck helps you manage the enormous datasets available through sites like Google Earth Engine.

Finally, just because GeoPandas doesn't tick many boxes doesn't mean you won't be using it. It's still the most popular way to wrangle geospatial data. There are just better ways to plot and explore the results.

## Summary

Geospatial data comprises vector and/or raster data that includes a reference to geographical location. In this chapter, we reviewed the more important Python libraries for plotting this type of data.

The most popular open source Python library for parsing geospatial data is GeoPandas, which also comes with plotting capability built on top of Matplotlib. As many other packages work with GeoPandas, you might find yourself using this library for preparing data while plotting the results using a different tool.

As with the InfoVis libraries discussed in the Chapter 16, your personal choice for a geospatial plotting library will depend largely on what you need to plot—both now and in the future—and how much effort you want to expend. To help you choose, Figure 17-16 provided a summary of the out-of-the-box distinguishing features of the major geospatial libraries. Keep in mind, however, that it's always possible to cobble-together a custom suite of packages using “bridging” libraries that fill-in missing capabilities.

## PART IV

## THE ESSENTIAL LIBRARIES

Of all the Python libraries that are important to science, NumPy, Matplotlib, and pandas are arguably the most essential. These three libraries form a triptych, with each panel built on the one before. Together, they serve as an immense canvas for most scientific and data analysis work in Python.

What makes these libraries essential? For one thing, they're mature, reliable, and used across many disciplines. As established libraries, they come with enormous support networks consisting of online forums, tutorials, and example use cases as well as many excellent print and ebooks dedicated to each. Further, they form the basis for other important libraries. Some knowledge of NumPy, Matplotlib, and pandas is needed to proficiently use Python in most scientific and engineering endeavors.

In the following three chapters, we'll look at each of these packages in turn. As whole volumes can be dedicated to each library, we'll focus on the purpose of the libraries, the components that have proven difficult or frustrating for new users, and the basic functionality needed to begin applying the packages to your own projects.

### NUMPY: NUMERICAL PYTHON

![](img/3b0a354c7b79ca72ad906e36596b24ff_524_0.png)

Short for Numerical Python, NumPy serves as Python's foundational library for numerical computing. It extends Python's mathematical capability and forms the basis of many scientific and mathematical packages. As a result, you'll need to understand NumPy in order to effectively use Python's scientific libraries such as Matplotlib (for plotting) and pandas (for data analysis).

NumPy is open source and comes preinstalled with Anaconda. It augments the built-in tools in the Python Standard Library, which can be too simple for many data analysis calculations. Using NumPy, you can perform fast operations, including mathematical, logical, shape manipulation, sorting, selecting, I/O, discrete Fourier transforms, basic linear algebra, basic statistical operations, random simulation, and more.

At the core of NumPy is the array data structure, which is basically a grid of values. By using precompiled C code, multidimensional arrays, and functions that operate on arrays, NumPy speeds up the running of slower
