memory parallelism at the R level, which is much easier to program than C/C++.
1 The situation is analogous to the famous message-passing package MPI; to really exploit MPI's power, one should write in C/C++, but writing in R in Rmpi, an interface to MPI (Chapter 8), is much easier and is often “fast enough” (Section 1.1.1). Also, Rdsms shows that shared-memory programming can run significantly faster than other parallel packages for R, for some applications.

In addition to Rdsms's direct value as a parallel package for R, it is also useful for us here in this chapter as a gentle introduction to shared-memory programming. The fact that R does the heavy lifting in terms of data and statistical operations means we can focus on learning shared-memory coding, more clearly than if we began with C/C++.

The chapter following this one will discuss shared-memory programming in C/C++, and the third chapter in the set will discuss GPU programming.

# ## 4.1 So, What Is Actually Shared?

The term shared memory means that the processors all share a common memory address space. Let’s see what that really means.

# ## 4.1.1 Global Variables

We won’t deal with machine language in this book, but a quick example will be helpful. A processor will typically include several registers, which are like memory cells but located inside the processor. In Intel processors, one of the registers is named RAX.2 Note that on a multicore machine, each core will have its own registers, so that for example each core will have its own independent register named RAX.

Recall from Section 2.5.1.1 that the standard method of programming multicore machines is to set up threads. These are several instances of the same program running simultaneously, with the key feature that they share memory. To see what this means, suppose all the cores are running threads from our program, and that the latter includes the Intel machine language instruction