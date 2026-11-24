
## Communicating the results

After you've crunched and mangled your data into the format you need and then analyzed the data to answer your questions, you need to present the results to management or the customer. Most people visualize and understand information better and faster when they see it in a graphical format rather than just in text.

Data science people use two major Python packages to communicate results: the R language and Matplotlib. We use Matplotlib to display our big data graphics, and if you've read Book 4, you've experienced Matplotlib firsthand.

## Maintaining the data

Maintaining the data is the step in data science that many people ignore. After they've asked their first round of questions and received their first round of answers, many professionals basically move on to the next project. However, there's a reasonable chance that at some point, perhaps much later, they will have to ask more questions about the same data.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_454_0.png)

Be sure to archive or document the following information so that you can restart a project quickly or, even more likely, reuse parts of the project for a new one:

- Data and sources
- Models you used to modify the data (including any exception data and “data throw-out criteria”)
- Queries and results

In many businesses, especially in the medical and financial service areas, there are legal reasons for preserving data and the means used to get to the conclusions.

- Using NumPy for data science
- Using pandas for fast data analysis
- Learning from your first data science project
- Visualizing with Matplotlib in Python

## Chapter 2
Exploring Big Data

In this chapter, you discover some of the tools and processes that data scientists use to format, process, and query data.

A number of Python-based tools and libraries as well as languages such as R are available for working with big data, but we decided to use NumPy for three reasons. First, it is one of the two most popular tools to use for data science in Python (the second most popular is Keras). Second, many AI-oriented projects use NumPy. And third, the highly useful Python data science package, pandas, is built on NumPy.

pandas is turning out to be an important package in data science. It encapsulates data in a more abstract way, making it easier to manipulate, document, and understand the transformations you make in the base datasets.

Matplotlib is a good Python-centric package for visualizing the results of big data analysis but requires a steep learning curve. However, this has been ameliorated to some degree by new add-on Python packages, such as seaborn and Plotly.

You'll use these three packages (NumPy, seaborn, and Plotly) as your introduction to data science. To download the code for this chapter, go to www.dummies.com/go/pythonaiofd3e, scroll down to the Downloads link, and click the link for the Book 5 code.

There are many different types of computers you can use to run data science programs. For these chapters, we used a Raspberry Pi 4B with 8GB. You can download a full image (includes NumPy, pandas, and Matplotlib) for your Bullseye 64-bit image Raspberry Pi 4B SD card by going to www.Dummies.com/go/pythonaiofd3e, scrolling down to the Downloads link, and downloading the 2023-09-23-PAIOSDcardV2.zip file.

Use a good-quality 32GB SD card! The default username is “pi” and the default password is “3.14.”

## Introducing NumPy, pandas, and Matplotlib

Anytime you look at the scientific computing and data science communities, three key Python packages keep coming up: NumPy, pandas, and Matplotlib. We discuss all three in this section.

## NumPy

NumPy adds tools for big-data manipulation to Python, such as large-array manipulation functions and high-level mathematical functions. NumPy is best at handling basic numerical computation such as means and averages. It also excels at the creation and manipulation of multidimensional arrays known as tensors or matrices. In Book 4, you use NumPy extensively in manipulating data and tensors in neural networks and machine learning. It’s an exceptional tool for artificial intelligence applications.

You can find numerous good tutorials for using and installing NumPy on the web. Following are some good step-by-step ones:

- Python NumPy — Introduction to ndarray (Part 1) www.machinelearningplus.com/python/numpy-tutorial-part1-examples/ (www.machinelearningplus.com/python/numpy-tutorial-part1-array-python-examples/): A good introduction to matrices (also known as tensors) and how they fit into NumPy.
- NumPy Tutorial (www.tutorialspoint.com/numpy): A nice overview of NumPy, including where it comes from and how to use it.
- NumPy Tutorial: Learn with Example (www.guru99.com/numpy-tutorial.html): Less theory, but a bunch of great examples to fill in the practical gaps after looking at the first two tutorials.

Here's a simple example of a NumPy program. This program builds a 2 x 2 matrix, and then performs various matrix-oriented operations on the matrix:

```
import numpy as np

x = np.array([[1, 2], [3, 4]])
print(np.sum(x))            # Compute sum of all elements; prints "10"
print(np.sum(x, axis=0))    # Compute sum of each column; prints "[4 6]"
print(np.sum(x, axis=1))    # Compute sum of each row; prints "[3 7]"
```

If you're installing NumPy on the Raspberry Pi, use this command first:

```
sudo apt-get install python3-numpy
```

## pandas

Python is great for manipulating and preparing data, but not so great for data analysis and modeling. pandas fills this gap.

pandas provides fast, flexible, and expressive data structures to make working with relational or labeled data more intuitive. We think that it’s the fundamental building block for doing real-world data analysis in Python. pandas performs well with tabular types of data (such as SQL tables or Excel spreadsheets) and is really good with time-series data (such as temperature taken hourly). pandas is yet another example of the power of using Python libraries to make your problem solving easier.

You may remember our discussion on data massaging methodology in Chapter 1 of this minibook, about dealing with missing or bad data. Data massaging is one of the things that pandas is designed for and does well. It also allows for complex hierarchical data structures, which can be accessed in an intuitive way using pandas functions. You can merge and join datasets as well as convert many types of data into the ubiquitous pandas data type, the DataFrame.

pandas is based on NumPy and shares the speed of that Python library, achieving a large speed increase when compared to straight Python code, especially code that loops through data.

pandas DataFrames are a way to store data in rectangular grids that can be easily examined. A DataFrame can contain other DataFrames, a one-dimensional series of data, a NumPy tensor (an array — here we go again with similarities to Book 4 on neural networks and machine learning), and dictionaries for tensors and matrices.

In addition to specifying data for your DataFrame, you can specify indexes and column names, which makes the code more understandable for data analysis and manipulation. You can access, delete, and rename your DataFrame components as you bring in more structures and join more related data into your DataFrame structure.

## Matplotlib

Matplotlib is a library that adds data visualization functions to Python. Matplotlib complements the use of NumPy in data analysis and scientific programs. It provides a Python object-oriented API (application programming interface) for embedded plots inserted in applications by using general-purpose GUI programs.

With Matplotlib, you can make elaborate and professional-looking graphs. You can even build live graphs that update while your application is running. This feature can be handy in machine-learning applications and data-analysis applications, where it’s good to see the system making progress toward some goal. With a real-time display, you may also see when the results are good enough or when further training is providing little benefit.

## Doing Your First Data Science Project

Time for us to put NumPy and pandas to work on a simple data science project. We will be working with data from the Kaggle website (www.kaggle.com). Kaggle is a Google-owned online community of data scientists and users. Kaggle allows users to find datasets, download the data, and use the data under very open licenses, in most cases. Kaggle also supports a robust set of competitions for solving machine-learning problems, often posted by companies that actually need the solution. Kaggle has good discussion communities that are helpful for beginners (www.kaggle.com/discussions).

## Diamonds are a data scientist's best friend

For this first problem, we chose the diamonds database because it has a fairly simple structure and only about 54,000 elements — easy for our Raspberry Pi computer to use. You can download it at https://www.kaggle.com/datasets/shivan25083/diamonds. Using Kaggle is free, but you do have to register and sign in.
