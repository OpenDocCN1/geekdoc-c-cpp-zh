# # A Tour of C++: Containers and Algorithms

> > *Why waste time learning when ignorance is instantaneous?*
> > — *Hobbes*

+   * Libraries
+     Standard-Library Overview; The Standard-Library Headers and Namespace
+   * Strings
+   * Stream I/O
+     Output; Input; I/O of User-Defined Types
+   * Containers
+   * *vector*, *list*, *map*, *unordered_map*; Container Overview
+   * Algorithms
+     Use of Iterators; Iterator Types; Stream Iterators; Predicates; Algorithm Overview; Container Algorithms
+   * Advice

# ## 4.1 Libraries

No significant program is written in just a bare programming language. First, a set of libraries is developed. These then form the basis for further work. Most programs are tedious to write in the bare language, whereas just about any task can be rendered simple by the use of good libraries.

Continuing from Chapters 2 and 3, this chapter and the next give a quick tour of key standard-library facilities. I assume that you have programmed before. If not, please consider reading a textbook, such as *Programming: Principles and Practice Using C++* [Stroustrup,2009], before continuing. Even if you have programmed before, the libraries you used or the applications you wrote may be very different from the style of C++ presented here. If you find this “lightning tour” confusing, you might skip to the more systematic and bottom-up language presentation starting in Chapter 6. Similarly, a more systematic description of the standard library starts in Chapter 30.