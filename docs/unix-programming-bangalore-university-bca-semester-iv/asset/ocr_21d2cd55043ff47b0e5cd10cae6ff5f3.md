![](bbox=[0.18, 0.12, 0.82, 0.48])

Figure explains how the pipes are used. As shown in the upper part of the figure, a pipe has an input end and an output end.

One can write into a pipe from the input end and read from the output end.

A pipe descriptor, therefore, has an array that stores two pointers. One pointer is for its input end and the other is for its output end. When a process defines a pipe it gets both the addresses, as shown in the middle part of above figure.

Let us suppose array pp is used to store the descriptors. pp[0] stores the write end address and pp[1] stores the read end address. Suppose two processes, Process A and Process B, need to communicate then the following should happen.

Process A should keep its write end open and close read end of the pipe. i.e The process which writes closes its read end of the pipe Similarly, Process B should keep its read end open and close its write end. i.e The process which read closes its write end of the pipe. This is what is shown in the lower part of Figure.

# Let us now describe how we may accomplish this

First we have a parent process which declares a pipe in it. Next we spawn two child processes. Both of these would get the pipe definition which we have defined in the parent. The child processes, as well as the parent,have both the write and read ends of the pipe open at this time.