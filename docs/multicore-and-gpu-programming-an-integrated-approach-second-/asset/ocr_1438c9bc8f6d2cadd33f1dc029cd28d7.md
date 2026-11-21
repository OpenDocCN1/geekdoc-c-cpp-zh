# # The Thrust template library

# In this chapter you will:

+   - Learn how to accelerate the development and ease the maintenance of GPU/multicore programs by using the Thrust library.
+   - Learn the data types used in Thrust and how to employ them to represent your problem data.
+   - Learn the algorithms implemented in Thrust and how to use them as building blocks in your own programs.
+   - Use Thrust with CUDA kernels to simplify CUDA development.

# ## 10.1 Introduction

Thrust is a C++ template library, both implementing and facilitating the implementation of parallel algorithms. Thrust’s syntax resembles the Standard Template Library (STL), making it easy for seasoned C++ programmers to transition to parallel programming without going through the process of mastering complex tools like CUDA. This chapter assumes that the reader possesses at least some basic knowledge of the STL class templates.

Originally, Thrust was introduced as a CUDA front-end, a library to simplify GPU programming. However, since version 1.6 Thrust includes support for CUDA, OpenMP, Intel Thread Building Blocks (TBB), and standard C++ as “device back-ends.” This means that a simple switch (programmatic or compiler command-line) can make the same Thrust-based source code run using any of the listed back-ends, utilizing Nvidia GPUs or multicore CPUs in the process. So, although we will be frequently referring to Thrust in the context of GPUs and CUDA, it is without question that Thrust can be used for harnessing the power of multicore CPUs as well.

Thrust provides the means for a developer to describe the computations that need to take place at a very high level, in the form of operations to be applied to a data collection. Thrust takes care of the “ugly” details of partitioning the data, deploying them, spawning the processes/kernels that perform the computation, and collecting the results. Thrust will try to do all these tasks in a near-optimal manner but it can be easily deduced given the complexity of these tasks that it trades off performance for ease-of-use. For example, when using the CUDA back-end, Thrust will try to maximize occupancy, although it has been reported many times in the literature that higher occupancy can lead to lower performance [60]. The exact extent of the trade-