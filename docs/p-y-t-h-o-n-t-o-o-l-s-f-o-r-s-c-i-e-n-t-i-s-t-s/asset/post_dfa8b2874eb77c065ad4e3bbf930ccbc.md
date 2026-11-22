
- Chapter 11, Functions and Modules: Introduces important concepts like abstraction and encapsulation, used to make programs easier to read and maintain.

- Chapter 12, Files and Folders: Introduces modules and functions for working with files, folders, and directory paths.

- Chapter 13, Object-Oriented Programming: Introduces the basics of object-oriented programming (OOP), used to make programs easier to maintain and update.

- Chapter 14, Documenting Your Work: Presents best practices for in-code documentation.

## Part III: The Anaconda Ecosystem

Part III introduces the Anaconda Python ecosystem and includes high-level summaries of many important scientific and visualization libraries, such as NumPy, pandas, and Matplotlib, and how to choose among the many options available. Part III includes the following chapters:

- Chapter 15, The Scientific Libraries: Overviews of the core scientific libraries grouped by function, such as data analysis, machine learning, language processing, computer vision, deep learning, and so on. Guidelines are provided for choosing among competing libraries, along with a discussion of methods and libraries for dealing with very large datasets.

- Chapter 16, The InfoVis, SciVis, and Dashboarding Libraries: Overviews of the most important libraries used to plot statistical and 3-D data and generate dashboards. Guidelines are provided for choosing among competing libraries.

- Chapter 17, The GeoVis Libraries: Overviews of the most important libraries used to plot geospatial data. Guidelines are provided for choosing among competing libraries.

## Part IV: The Essential Libraries

Part IV introduces you to the basics of working with NumPy, Matplotlib, and pandas—the “Big Three” of Python scientific libraries. These libraries are important and widely popular ones on which many others are based.

Part IV includes the following chapters:

- Chapter 18, NumPy: Numerical Python: Introduces NumPy, the module used for mathematical calculations in Python. Many useful scientific libraries such as pandas and Matplotlib are built on NumPy. This section covers some of its key concepts and base functionality.

- Chapter 19, Demystifying Matplotlib: Covers the basics of Matplotlib, the granddaddy of plotting in Python, including some of its more confusing aspects.

- Chapter 20, pandas, seaborn, and scikit-learn: Introduces pandas, the Python library designed for data loading, manipulation, and analysis. It offers data structures and operations for manipulating numerical tables and time series and includes data visualization functionality. This chapter is built around a machine learning classification problem that also involves seaborn, used for easier Matplotlib plotting, and scikit-learn, used for building predictive models.

- Chapter 21, Managing Dates and Times with Python and Pandas: Addresses methods for working with dates and times in both native Python and pandas.

## Appendix

The appendix presents answers to the “Test Your Knowledge” challenges throughout the book.

## Updates and Errata

This book will likely have multiple printings, and you can check for any updates or corrections at https://www.nostarch.com/python-tools-scientists. In the event you find any typos or errors, please report them to errata@nostarch.com. Be sure to include the book’s title and the page numbers affected (ebook readers should mention the chapter and the subsection).

As Python, Anaconda, and the scientific libraries are constantly evolving, I provide links to their official sites where appropriate so that you can always find the most up-to-date information regarding these products.

## Leaving Reviews

If you find this book helpful, please take the time to leave an online review, even if it’s just a ranking with stars. Your unbiased opinion will help other users navigate the increasingly crowded market of Python programming books.

## PART I

### SETTING UP YOUR SCIENTIFIC CODING ENVIRONMENT

In Part I, you'll create a scientific coding environment to build upon for years to come. You'll start by installing Anaconda, a distribution of Python that works on Windows, macOS, and Linux and provides access to the science libraries we'll use in this book. You'll then learn to use the conda package and environment manager to keep your projects organized and up to date. After that, you'll familiarize yourself with the popular coding tools Jupyter Qt console, Spyder, Jupyter Notebook, and JupyterLab.

These coding tools help you write code, run code, and review the output, and are summarized in Table I-1. If you're unsure of the meaning of any of the terminology in the table, see the “Terminology” sidebar.

### Table I-1: Coding Tool Summaries

| | Qt Console | Notebook | Spyder | JupyterLab |
|---|---|---|---|---|
| **Link** | https://qtconsole.readthedocs.io/ | https://jupyter-notebook.readthedocs.io/ | https://docs.spyder-ide.org/current/index.html | https://jupyterlab.readthedocs.io/en/stable/ |
| **Description** | A terminal-like GUI application with inline plotting, suitable for such tasks as inline figures, syntax highlighting, media export, session export, and more. Good for learning and teaching. | A web-based computing platform that allows you to combine live code, equations, widgets, visualizations, narrative text, images, and video in a single document. | A scientific IDE with features for editing, analysis, debugging, and profiling, plus data exploration, interactive execution, introspection, and visualization. | A Jupyter-like interface for Jupyter that lets you work with documents and activities such as Jupyter text editors, notebooks, and custom components in a flexible, integrated, and extendable manner. |

The Jupyter Qt console lets you execute commands inside windows called IPython interpreters and immediately displays the results. You can use this console to interact with and visualize data. It’s also great for learning Python.

The famous Jupyter Notebook is a web application that allows you to create and share documents that contain live code, equations, visualizations, and narrative text. It’s a wildly popular tool for data science that lets you do everything from exploring and cleaning data to producing polished and interactive reports, presentations, and dashboards. Using the cloud-based JupyterHub, you can serve Jupyter notebooks to multiple users such as a class of students or a scientific research group.

Spyder and JupyterLab are integrated development environments (IDEs). An IDE is an application that provides programmers with a set of tools for software development. For example, an IDE might include tools for debugging software and timing how long the code, or parts of the code, take to run. IDEs are built to work with specific application platforms and remove barriers involved in the development life cycle. They are generally used for more heavy-duty programming than is normally done in consoles or notebooks. JupyterLab, the next-generation user interface for Anaconda’s Project Jupyter, combines the classic Jupyter Notebook with a user interface that offers an IDE-like experience. It will someday replace Jupyter Notebook.

These coding tools are products of Interactive Python (IPython), a command shell used for interactive computing. (A command shell exposes the operating system’s services to a program or human user.) IPython is still evolving, and in 2015 the project split so that the language-agnostic parts, such as the notebook format, Qt console, web applications, message protocol, and so on, were put in the Jupyter project.

The name _Jupyter_ references the Julia, Python, and R languages, though the project supports more than 40 languages. After the split, some terms changed. Most notably, IPython Notebook became Jupyter Notebook. There is also some overlap in the functionality of IPython products. This can cause confusion, especially given the volume of online articles and tutorials that reference the old terminology. If you're interested in the history of IPython and Jupyter Notebook, check out the datacamp blog post “IPython or Jupyter?” at _https://www.datacamp.com/community/blog/ipython-jupyter/_.

## TERMINOLOGY

### Debugging

A multistep process for finding, isolating, and resolving problems that prevent proper program operation, known as _bugs_. Debugging is usually performed with a program called, appropriately, a _debugger_. Debuggers run the problem program under controlled conditions in a step-by-step mode to track its operations. This typically involves running or halting the program at specific points, skipping over certain parts, displaying memory content, showing the position of errors that cause the program to crash, and so on.

### Extensible

_Extensibility_ is a principle used in software engineering and systems design that indicates whether a tool provides for future growth. JupyterLab, for example, is designed as an extensible environment. JupyterLab extensions are add-ons that provide new interactive features to the JupyterLab interface. For instance, _JupyterLab LaTeX_ is an extension that lets you live-edit LaTeX documents. _JupyterLab Plotly_ is an extension for rendering Plotly charts, and _JupyterLab System Monitor_ lets you monitor your own resource usage, such as memory and CPU time. You can even write custom plug-ins for your own projects.

### IDE

An IDE is a coding tool that integrates other specialized utilities into a single programming environment. Among these specialized tools are a text editor, a debugger, functions for autocompleting code, functions for highlighting mistakes, file managers, project managers, a performance profiler, a deployment tool, a compiler, and so on. By combining common software-writing tools into a single application, IDEs increase programmer productivity and make it easier to manage big projects with lots of interrelated scripts. The downside is that IDEs can be heavy, meaning they take up a lot of system resources. They can also be a bit intense for beginners and those who need to write only relatively simple scripts.

(continued)
