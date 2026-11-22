x- and y-axes, to make a plot. But this ease of use comes with a few down-
sides. The plots are not as customizable as those made in Matplotlib, and
there's no 3D plotting capability.

On the other hand, all Altair plots can be made interactive, meaning
that you can zoom, pan, highlight plot regions, update linked charts with
the selected data, enable tooltips that let you hover the cursor over points for
detailed information, and so on. Altair visualizations require a JavaScript
frontend to display charts and so should be used with Jupyter notebooks
or an integrated development environment (IDE) with notebook support.

Unlike Matplotlib and other imperative plotting libraries that build plots
step by step with no intermediate stages, Altair is declarative by nature, and
generates a plot object, in JSON format, from which the plot can be recon-
stituted. JSON, short for JavaScript Object Notation, is a file and data inter-
change format that uses human-readable text to store and transmit data
objects. Thus, Altair does not produce plots consisting of pixels, but plots
consisting of data plus a visualization specification.

Because declarative plotting objects store your data and associated
metadata, it's easy to manipulate the data during the plot render command
or visualize it alongside or overlaid with other data. It can also result in very
large visualization file sizes or entire datasets stored in your Jupyter note-
book. Although there are some workarounds to help you manage memory
and performance issues, the library's documentation recommends plotting
no more than 5,000 rows of data (see https://altair-viz.github.io/user_guide/faq
.html#altair-faq-large-notebook/).

Another drawback of using JSON is that it can be hacked if used with
untrusted services or untrusted browsers. This can make the hosting web
application vulnerable to a variety of attacks.

# Bokeh

Bokeh is an open source visualization library that supports the creation of
interactive, web-ready plots from very large or streaming datasets. Bokeh
(pronounced "BO-kay") takes plots defined using Python and automatically
renders them in a web browser using HTML and JavaScript, the dominant
programming languages used for interactive web pages. It's one of the
better-maintained and supported libraries and comes preinstalled with
Anaconda.

Bokeh can output JSON objects, HTML documents, or interactive
web applications. It has a three-level interface that provides increasing
control over plots, from the simple and quick to the painstakingly detailed.
However, unlike Matplotlib, Bokeh does not have high-level methods for
some common diagrams such as pie charts, donut charts, or histograms.
This requires extra work and the use of additional libraries such as NumPy.
Support for 3D plotting is also limited. Thus, from a practical standpoint,