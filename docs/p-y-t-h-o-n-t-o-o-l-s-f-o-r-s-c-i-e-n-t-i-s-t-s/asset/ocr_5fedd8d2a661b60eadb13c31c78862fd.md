![](bbox=[0.25, 0.06, 0.85, 0.21])

Figure 15-1: The core components of the SciPy ecosystem (courtesy of https://SciPy.org)

In the following sections, we take a high-level look at these libraries. Then, in later chapters, we take deeper dives into NumPy, Matplotlib, and pandas.

# ## NumPy

Short for Numerical Python, NumPy is Python's dedicated library for performing numerical calculations. It supports the creation of large, multi-dimensional arrays and matrices and provides a large collection of high-level mathematical functions to operate on these arrays. NumPy is considered a basic package for scientific computing with Python, but I would also call it foundational because many other important libraries such as pandas, Matplotlib, SymPy, and OpenCV are built on top of it.

NumPy includes data structures, algorithms, and “glue” needed for most scientific applications involving numerical data. Operations in NumPy are faster and more efficient than competing functionality in the Standard Library that ships with Python. Having knowledge of NumPy is important to being able to use most, if not all, scientific Python packages, so we’ll take a closer look at it in Chapter 18.

# ## SciPy

The scientific library SciPy is designed for mathematics, science, and engineering, and addresses many standard problem domains in scientific computing. It’s built on and supplements NumPy and provides many user-friendly and efficient numerical routines, such as routines for numerical integration, interpolation, optimization, linear algebra, statistics, fast Fourier transforms, signal and image processing, and the solving of differential equations. It extends the linear algebra routines and matrix decompositions provided in NumPy and provides access to many physical constants and conversion factors.