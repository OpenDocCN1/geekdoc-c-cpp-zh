NOTE If a package you want isn't available from Anaconda, you can try installing it from the Python Package Index (PyPI.org/) using pip, which conda installs by default in conda environments (see the “Conda and PIP” sidebar on page 24).

Remember that we wanted to add NumPy and pandas. Because NumPy is a requirement for pandas, it’s included in the pandas dependencies list. Consequently, you need to install only pandas. Enter pandas in the search box at the top of the right pane (Figure 2-8). Then, click the checkbox next to the pandas package and click Apply at the lower right. To install multiple packages at the same time, click each of the corresponding checkboxes prior to clicking Apply.

![](bbox=[0.253, 0.28, 0.896, 0.68])

Figure 2-8: Finding and installing the pandas package on the Environments tab

A new dialog opens and, after a few moments, displays a list of packages on which pandas is dependent (Figure 2-9). As you can see, NumPy is among them. Click the Apply button to complete the installation of pandas.

If you switch to the Installed list, the number of installed packages will have increased, and the list will include both pandas and NumPy. Be aware that you might need to clear the Search Packages box to see the full list.