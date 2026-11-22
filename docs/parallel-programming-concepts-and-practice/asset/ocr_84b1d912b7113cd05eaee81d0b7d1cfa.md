![](bbox=[0.265, 0.118, 0.705, 0.368])

**FIGURE 10.1**
UPC++ software stack.

![](bbox=[0.335, 0.465, 0.665, 0.605])

**FIGURE 10.2**
Abstraction of the memory model in PGAS languages.

At the time of writing this book UPC++ is a novel library and its mechanism for installation and execution depends on the hardware and software of the system. We recommend to follow the guidelines of the UPC++ community for updated information [12].

The basic ideas about how setting up UPC++ code are presented in Section 10.2. We continue by describing how to efficiently work with global partitioned memory in Section 10.3, where the concepts of shared arrays and pointer privatization are used to develop a parallel vector update routine. Additional features to efficiently manage the memory model such as global pointers and collectives are introduced in Section 10.4 as part of a code to count the number of occurrences of a letter in a text in parallel. Section 10.5 presents UPC++ locks and uses them for parallel image histogramming. Finally, remote function invocation is employed in Section 10.6 to accelerate the drawing of Mandelbrot sets.