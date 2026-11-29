edges. A node starts computing when all of its inputs are available, something the implementation keeps track of automatically. Here is a visual interpretation of dataflow where different nodes perform different operations for some computation, such as “filter,” “fade in,” and “fade out”:

![](bbox=[0.265, 0.213, 0.796, 0.358])

Data parallelism does not have explicit threads or nodes running different parts of the program at different times. Instead, it has primitives for parallelism that involve applying the same operation to different pieces of data at the same time. For example, you would have a primitive for applying some function to every element of an array. The implementation of this primitive would use parallelism rather than a sequential for loop. Hence, all the parallelism is done for you provided you can express your program using the available primitives. Examples include vector instructions on some processors and map-reduce-style distributed systems. Here is a visual interpretation of data parallelism:

![](bbox=[0.326, 0.553, 0.733, 0.915])