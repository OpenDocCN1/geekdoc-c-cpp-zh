
The same treatment should be extended to the data collection cost, although the constants need not be the same:

$t_{coll}^{(i)} = l_i(c \cdot part_i \cdot L + d).$ (11.8)

The above example serves to show both the kind of cost models we can use in DLT analysis and the process through which they can be derived, i.e., benchmarking. Eqs. (11.5), (11.7), and (11.8) constitute generic cost models that can be customized to reflect specific scenarios. In the following section we show how these models can provide us with both optimization guidelines and an extraordinary insight into the performance behavior of parallel platforms, as they can yield closed-form solutions to the partitioning and distribution problems.

An alternative to establishing the cost models off-line (before parallel execution) is to derive them during runtime. For example, it is possible that the execution cost varies wildly based on the quality of the input data and not just their volume (e.g., video transcoding cost may depend on the genre of the input movie, e.g., adventure, animation, romance, etc., and not just on the resolution and frame rate [13]). Such a scenario would make predetermined model parameters inaccurate, and these would in turn compromise the efficiency of the partitioning.

Runtime model calculation could involve the separation of the execution into two phases (three or more phases may be used to hide the delay between measuring the initial performance and calculating the model parameters and resulting partitioning by the master): an initial benchmarking phase that serves to calculate the cost models and a second processing phase where the remaining workload is partitioned appropriately [13,36].

## 11.3.2 Communication configuration

Eqs. (11.5), (11.7), and (11.8) constitute generic enough models to capture the computation and communication cost of many applications. Before we can use them to solve the partitioning problem, we must determine the communication setup of the application. We have to answer three questions:

- 1. How many compute nodes can receive load and return results simultaneously? Possible answers are one (1-port) or all (N-port). Using a single-port configuration is not really a hardware limitation, but rather a software design feature. Contemporary networking hardware and software stacks allow the buffering and sending of messages to multiple destinations concurrently. However, if this is done via time division multiplexing, communication costs become larger as the capacity of the communication medium has to be shared. In general, an evaluation of possible design approaches should be carried out.

![](img/3bb2d26f75394d1c5a3c31f11b290faf_913_0.png)

FIGURE 11.6 Average communication speed per node for an N-port setup, for an intranet of PC workstations connected over 1 Gbps Ethernet.

Fig. 11.6 shows the test results of measuring communication speed on an intranet of Linux-running machines connected with 1 Gbps Ethernet. The measurements were conducted over 100 runs with a message size of $10^7$ bytes sent via MPI_Isend calls. A modified "ping-pong" program was used to measure the times.

- 2. Is it possible to start the computation prior to the completion of the transfer of the load assigned to a node? If the answer is negative we have block-type tasks; if it is positive we have stream-type tasks. The decision between the two options depends on the software architecture and the nature of the input data. Stream-type computation is generally more complex to set up and run correctly, as one has to ensure that the part(s) of the input data required for processing are available at the proper time.

- 3. In how many phases is the distribution and/or collection taking place? In the simplest of cases we have only one phase, but we can also employ multiple ones, especially when block-type computations are involved, in order to minimize the time before the computations can commence. The former case is called single-installation, while the latter is called multiple-installation distribution. Multiple-installation distribution can be considered a form of "streaming," as it allows the computation to start before all the assigned data become available at a node. Installments may be fixed to an a priori specified size (e.g., the data are split into k equal pieces [49]), or they could be determined based on the optimization of an objective function [12].

Multiple-installation strategies are also referred to in the literature as "multi-round" strategies. In [64] the authors show that the multiple-installation problem is in its general form NP-hard (via reduction from 2-partition). Fortunately, problem-specific conditions (e.g., when no result collection is required) or model simplifications (e.g., assuming homogeneous communication links) allow us to solve this problem, either in closed form or using some other exact (e.g., linear programming) or approximation technique.

![](img/3bb2d26f75394d1c5a3c31f11b290faf_914_0.png)

FIGURE 11.7 Gantt charts of four samples from the plethora of possible communication configurations. The graphs are not supposed to be comparable as far as their duration is concerned. Also the optimality of the sequences is not considered here.

Fig. 11.7 shows contrasting examples of a subset of the possible arrangements. The one to be selected for the final analysis step depends on the software architecture and the application at hand. For example, stream-type tasks could be used for our image sharpening example: assuming a row-wise distribution of an image, the arrival of three rows is sufficient for the start of the computation if a 3 x 3 kernel is used. The problem is writing a program that can figure out when rows become "locally" available, i.e., ready for processing.

We might be tempted to conclude that there are only eight possible configurations that need to be examined. However, when multiple installations are used, the number of installations becomes a factor 9. And the questions do not stop there: Are all the installations identical? Does the first installment need to carry additional data or not? Is the collection also performed in multiple installments? Are all nodes available from the beginning of the execution, or might they become available some time later? Is the master node participating in the processing of the load? If it does, does it have a co-processor that handles all the communications (i.e., equipped with a communication front-end) while it is processing, or does it have to wait until all data are sent out to the workers before it can process its share of the load?

These questions clearly illustrate that there are many possibilities, well beyond the product of the three binary alternatives listed above. A clear understanding of the parallel platform and the desired software design is critical for setting the proper specification in this step.

## 11.3.3 Analysis

Performing analysis using equations (11.5), (11.7), and (11.8) can be a challenge. These equations cannot produce closed-form solutions for all the possible communication configurations in their generic form; they need to be simplified.

The procedure used for the analysis is more or less the same regardless of the communication configuration:

- 1. Establish a relation between $part_i s$ and $part_0$.
- 2. Use the normalization equation (11.1) to derive a closed-form solution for $part_0$.
- 3. Use the solution to $part_0$ to calculate the other $part_i s$ and the overall execution time.$^{10}$

In this section we analyze two cases:

- *$N$-port, block-type, single installment: This is a commonly used communication configuration. It is precisely the setup used by a master node that makes MPI_Isend() calls to distribute the input data to the workers of a distributed-memory parallel machine.
- *1-port, block-type, single installment: We derive the solution for the kernel convolution (e.g., image sharpening) example used in this section. For single-port setups, the optimum sequence also has to be established. This is a more intricate procedure, for which our simple example is well suited to show how it can be performed.

In both cases we assume that the parallel platform is made up of a master and multiple worker nodes arranged in a single-level tree with the master at the root, as shown in Fig. 11.8. We also assume that the master is participating in the computation and it is equipped with a communication front-end, allowing it to compute while communicating with the workers.

### 11.3.3.1 N-Port, block-type, single-installment solution

Our goal is to minimize the overall execution time. It is obvious that the only arrangement capable of achieving this is the one shown in Fig. 11.9. It is easy to prove that any other configuration that allows nodes to terminate at different times is liable to further reduction in execution time, by taking load from the nodes that finish last and assigning it to the nodes that finish first. So the only optimum configuration is the one where all nodes finish at the same time.
