columns, rows, headers, and so on. And unlike NumPy, on which it’s built, pandas can handle heterogeneous data types such as mixtures of text and numbers.

We’ll also use the seaborn library (https://seaborn.pydata.org/), which wraps Matplotlib to produce more attractive and easier visualizations. It represents a nice compromise between the highly customizable but verbose syntax of Matplotlib and the bare-bones simplicity of pandas. Even better, seaborn is tightly integrated with pandas for seamless plotting and effective data exploration.

Lastly, the scikit-learn library (https://scikit-learn.org/) is Python’s primary general-purpose machine learning toolkit. It provides algorithms for classification, regression, clustering, dimensionality reduction, preprocessing, and model selection.

In the sections that follow, you’ll apply these libraries to a real-world problem and observe how they work together. But, due to their enormous size and scope, we won’t be able to study them in-depth. Whole books have been dedicated to each, and the admittedly non-exhaustive pandas overview in Wes McKinney’s Python for Data Analysis, 2nd edition requires no less than 270 pages!

If you’d like a complete picture, I list some additional resources in the “Summary” section at the end of this chapter. You can also find useful tutorials and examples in the official websites, cited previously.

# Introducing the pandas Series and DataFrame

The pandas library contains data structures designed for working with common data sources such as Excel spreadsheets and SQL relational databases. Its two primary data structures are series and DataFrames. Other libraries, like seaborn, are designed to integrate well with these data structures and supply additional functionality, making pandas a great foundation to any data science project.

# The Series Data Structure

A series is a one-dimensional labeled array that can hold any type of data such as integers, floats, strings, and so on. Because pandas is based on NumPy, a series object is basically two associated arrays. One array contains the data point values, which can have any NumPy data type. The other array contains labels for each data point, called indexes (Table 20-1).

Table 20-1: A Series Object

| Index | Value |
|---|---|
| 0 | 42 |
| 1 | 549 |
| 2 | ' Steve ' |
| 3 | -66.6 |