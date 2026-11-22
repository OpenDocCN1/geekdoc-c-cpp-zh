![](bbox=[0.145, 0.105, 0.735, 0.445])

FIGURE 7-8: Using multiple consumer/producers

The parallel examples in this chapter simply make the LineIn and LineOut arrays two-dimensional so that each line has its own storage area. Another approach to storing the data that is passed along the pipeline is to dynamically allocate separate variables for each line as they are read in. Once the data has been consumed, the variable can then either be freed or passed back to the first pipeline for reuse.

The two parallel examples are based on OpenMP and TBB. There is no Cilk Plus example, but you can find an example of a pipelined application at http://software.intel.com/en-us/articles/a-parallel-bzip2/.

# The Serial Version

Listing 7-15 shows the serial version of the pipelined application. The outer for loop in main() applies the three pipeline stages, one line at a time.

+   - In the first stage, a line of the file Test.data is read, and the data is placed in the array LineIn.
+   - The second stage of the pipeline calculates the square root of all the integers stored in LineIn. Rather than using a library call to calculate the square root, a slower, hand-rolled sqroot() function is used. Using this slower function helps to give the pipeline sufficient work to do, which is helpful for demonstration purposes. The results of the square root operation are stored as floats in LineOut.
+   - The last stage of the pipeline writes the results held in LineOut to the file Root.data.