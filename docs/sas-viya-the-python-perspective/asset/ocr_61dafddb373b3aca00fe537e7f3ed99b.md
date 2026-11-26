![](bbox=[0.1, 0.04, 0.94, 0.37])

The plotting interface that is supplied by Pandas DataFrame is useful for quick plots, and it offers a fair number of customization features. However, the DataFrame methods support only static plots. For interactive environments such as Jupyter notebooks, consider Plotly and Cufflinks.

# Plotting DataFrames with Plotly and Cufflinks

Plotly is another popular plotting package for Python as well as for several other languages. Although you can use the Plotly Python interface directly, it's easier to plot DataFrames with the additional package named Cufflinks. The Cufflinks package adds an iplot method to DataFrames that works much like the plot method. Note that at the time of this writing, Plotly and Cufflinks were not included in the Anaconda Python distribution, so you might need to install them separately.