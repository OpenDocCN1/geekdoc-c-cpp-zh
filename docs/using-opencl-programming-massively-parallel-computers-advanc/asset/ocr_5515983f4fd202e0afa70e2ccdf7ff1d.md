![](bbox=[0.22, 0.05, 0.78, 0.39])

# Figure 2.9: Out-of-order queue execution

unique and can be used to identify a particular kernel execution instance. The event wait list contains a list of event objects. A command can execute only if the commands identified by events in this list are finished.

In figure 2.9, there is an example of this queue execution model. This is the same algorithm, but with events defined. The command number 1 does not have any dependencies (empty event wait list), so it can execute immediately. Commands 2 and 3 can be executed concurrently just after command 1. Command 4 must wait for both commands 2 and 3. Command 5 can be executed immediately after command 2.

Note that commands 3 and 4 can be executed concurrently, but it is also possible that OpenCL implementation will run them sequentially. In this example, the commands could be put into queue in any order. The implementation can execute some commands (like 2 and 3) in parallel. Remember that commands are usually highly parallel algorithms themselves. This queue construction allows for a task and data parallel computing mixture.

The example for creating an out-of-order command queue can be seen in listing 2.25 for c and in listing 2.26 for C++. The out-of-order type of command queue is driven by the bitfield value CL_QUEUE_OUT_OF_ORDER_EXEC_MODE_ENABLE.

Simple command queue usage following the example algorithm in figure 2.9 can be seen in listing 2.27 for C and in listing 2.28 for C++. In this code, the indexing is from zero instead of one in order to follow C and C++ convention.

The function clEnqueueTask enqueues a simple task – the kernel that is executed in only one instance. The last three parameters are for setting up events. The third parameter determines the size of the list of events to wait for. The fourth parameter points to the list of events that have to finish before this kernel can execute.