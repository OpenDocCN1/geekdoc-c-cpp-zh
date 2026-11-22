The steps to introduce Cilk Plus holders into the benchmark are as follows (see Figure 16-15):

+   1. The main loop is parallelized using the keyword cilk_for.
+   2. A set of wrapper classes is written that act as the interface between a cilk::holder and the shared variables.
+   3. Each shared variable is declared to be one of the new myholder wrappers.

![](bbox=[0.15, 0.23, 0.78, 0.6])

FIGURE 16-15: The steps to introduce Cilk Plus holders into the application

# Developing the Wrappers

In the three previous examples of parallelizing the benchmark, the shared variables were either reduced in scope, their access locked, or the variables duplicated. For the purpose of the benchmark, duplicating the variables is a legitimate approach and has proved to be the best performing solution.

# Cilk Plus Hyperobjects

Cilk Plus's hyperobjects are designed to help fix data race problems associated with shared variables. In the case of the Dhrystone benchmark, the cilk::holder objects can be used to provide local variables for each worker (that is, each thread). Holders are discussed in Chapter 6, “To Parallelize.”

Listing 16-1 shows how a wrapper can be placed around a cilk::holder object to provide almost transparent local storage. It is transparent in the sense that very little of the legacy code needs to be changed to use the wrapper class.

Without these wrappers, every access to the global variables would have to be modified to call the function operator. As you can see, however, the use of the function operator is hidden in the overloaded operators of the class myholder. For example, operator-> calls the m_holder() function operator in the implementation code.