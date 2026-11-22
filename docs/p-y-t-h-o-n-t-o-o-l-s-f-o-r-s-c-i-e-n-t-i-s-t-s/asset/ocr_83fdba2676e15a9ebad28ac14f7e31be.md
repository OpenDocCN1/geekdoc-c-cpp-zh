integrates better with Jupyter Notebook than Dash or Streamlit. It’s arguably the next choice if you’re already using Jupyter Notebook, and Voilà is not flexible enough for your needs.

Like Streamlit, Panel works with visualizations from multiple libraries, including Bokeh, Matplotlib, HoloViews, and more, making them instantly viewable either individually or when combined with interactive widgets that control them. Being integrated with the HoloViz family, including GeoViews, Panel is especially good for handling geospatial data.

Panel objects are reactive, immediately updating to reflect changes to their state. This makes it easy to compose viewable objects and link them into simple one-off apps to do a specific exploratory task. You then can reuse the same objects in more complex combinations to build more ambitious apps. You can also share information between multiple pages so that you can build full-featured multipage apps. To see some example dashboards and how Panel works with multiple plotting libraries, visit https://panel.holoviz.org/gallery/index.html.

# Choosing a Plotting Library

Even the simplest plotting libraries in Python require a bit of time and effort to learn, so you can’t realistically learn them all. But with so many plotting choices available, how do you choose among them?

The throwaway answer is that it depends on what you’re trying to do. But there’s more to it than that. You need to look beyond your immediate needs. What will you be doing next year? What are your teammates and clients using? How do you position yourself for the long term, to reduce the number of libraries you need to learn?

The following sections are designed to help you choose the best library, or combination of libraries, for you. They include the libraries we’ve discussed so far and address the following criteria:

+   - **Size of dataset** The number of data points you need to plot
+   - **Types of plots** The types of plots you plan to make, from statistical charts to complex 3D visualizations
+   - **Format** The way you plan to present the data, such as static plots, Jupyter notebooks, interactive dashboards, and so on
+   - **Versatility** A library’s range of capabilities, such as ease of use, the ability to make sophisticated plots, and dashboarding support
+   - **Maturity** The age of the library

For the first four criteria, we’ll look at native, out-of-the-box functionality. Although it’s always possible to extend the capabilities of a given library by using another library (for example, to enable interactivity), the assumption here is that the average user will want to avoid these types of complications.

And remember, we’re only discussing a subset of the most popular plotting libraries. If you have highly specialized requirements, you’ll need to perform an online search to find the most appropriate tool available.