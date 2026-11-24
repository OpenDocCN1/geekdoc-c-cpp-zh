# Aims and Objectives:

+   - To use Anaconda to program Python.
+   - To introduce the numerical python package NumPy (or numpy).
+   - To introduce the MatPlotLib (or matplotlib) plotting package.
+   - To introduce symbolic computation using SymPy (or sympy).

At the end of the chapter, the reader should be able to

+   - install Anaconda and launch Spyder and jupyter notebooks;
+   - manipulate lists, arrays, vectors, matrices and tensors;
+   - plot simple curves and annotate;
+   - carry out simple symbolic computation.

# 2.1 A TUTORIAL INTRODUCTION TO NUMPY

NumPy is a library that allows Python to compute with lists, arrays, vectors, matrices and tensors. Recall that lists were introduced in Chapter 1. For more detail, the reader is directed to [1] and to the URL:

https://docs.scipy.org/doc/numpy/reference/.

# 2.1.1 Tutorial One: An Introduction to NumPy and Arrays (30 Minutes)

The reader should copy the commands after the prompt In [n]: in the Console Window (see Figure 2.2). There is no need to copy the comments, they are there to help you. The reader is encouraged to make up their own examples in order to fully understand the command lines below. Important notes are listed below the list of command lines.

| Python Command Lines | Comments |
|---|---|
| In[1]: import numpy as np | # Import numpy into the np namespace. |
| In[2]: A = np.arange(5) | # An array, A=[0 1 2 3 4 ]. |
| In[3]: print(A) | # Print the array. Note, no commas. |
| In[4]: A.tolist() | # Convert an array to a list. |
| In[5]: print(Out[4]) | # You can use previous Output. |
| In[6]: u = np.array([1 , 2 , 3]) | # A 3D vector and rank one tensor. |
| In[7]: v = np.array([4 , 5 , 6]) | # A 3D vector. |
| In[8]: np.dot(u , v) | # The dot product of two vectors. |
| In[9]: np.cross(u , v) | # The cross product of two vectors. |