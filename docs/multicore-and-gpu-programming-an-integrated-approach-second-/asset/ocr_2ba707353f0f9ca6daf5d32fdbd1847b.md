The same treatment should be extended to the data collection cost, although the constants need not be the same:

$t_{coll}^{(i)} = l_i(c \cdot part_i \cdot L + d).$ (11.8)

The above example serves to show both the kind of cost models we can use in DLT analysis and the process through which they can be derived, i.e., benchmarking. Eqs. (11.5), (11.7), and (11.8) constitute generic costs models that can be customized to reflect specific scenarios. In the following section we show how these models can provide us with both optimization guidelines and an extraordinary insight into the performance behavior of parallel platforms, as they can yield closed-form solutions to the partitioning and distribution problems.

An alternative to establishing the cost models off-line (before parallel execution) is to derive them during runtime. For example, it is possible that the execution cost varies wildly based on the quality of the input data and not just their volume (e.g., video transcoding cost may depend on the genre of the input movie, e.g., adventure, animation, romance, etc., and not just on the resolution and frame rate [13]). Such a scenario would make predetermined model parameters inaccurate, and these would in turn compromise the efficiency of the partitioning.

Runtime model calculation could involve the separation of the execution into two phases (three or more phases may be used to hide the delay between measuring the initial performance and calculating the model parameters and resulting partitioning by the master): an initial benchmarking phase that serves to calculate the cost models and a second processing phase where the remaining workload is partitioned appropriately [13,36].

# 11.3.2 Communication configuration

Eqs. (11.5), (11.7), and (11.8) constitute generic enough models to capture the computation and communication cost of many applications. Before we can use them to solve the partitioning problem, we must determine the communication setup of the application. We have to answer three questions:

+   1. How many compute nodes can receive load and return results simultaneously? Possible answers are one (1-port) or all (N-port). Using a single-port configuration is not really a hardware limitation, but rather a software design feature. Contemporary networking hardware and software stacks allow the buffering and sending of messages to multiple destinations concurrently. However, if this is done via time division multiplexing, communication costs become larger as the capacity of the communication medium has to be shared. In general, an evaluation of possible design approaches should be carried out.