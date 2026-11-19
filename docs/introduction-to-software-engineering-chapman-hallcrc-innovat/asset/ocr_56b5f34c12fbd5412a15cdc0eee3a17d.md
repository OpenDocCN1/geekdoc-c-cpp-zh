model that is then used to predict the behavior of the software after delivery. The organization used for the reliability model in this type of situation is described in Figure 6.12.

The reason for application of a software reliability model to a software system is to determine the probability distribution of software faults over time. The key variable is the time between distinct software faults, or the interfailure time. This means that the number and timing of faults occurring at each checkpoint in the development process is obtained and the data is then analyzed. The checkpoints can be continually examined during the testing process at regular time intervals or at milestones in the development of the source code. A commonly used milestone is the completion of an internal release for the software. Ideally, the information is collected on a per-system or, better yet, on a per-module basis. For simplicity of discussion, we will restrict our attention to a single reliability test of an entire system.

The method of data collection is interesting. The objective is to count the number of failures at each checkpoint in a way that is consistent with the way that the software will actually behave when it is placed into service. In practice, this means that an operational profile must be obtained.

An operational profile is a set of inputs to the software, based on an assessment of how the software will be used in practice. This involves setting likely usage percentages, with sequences of appropriate user inputs also selected. The set of selected inputs is written to a file, which is used as a script to drive the operation of the software that is to be tested for its reliability. Any necessary external data files would also be included. The performance of the software on all of the scripts is evaluated for software faults. The scripts should be considered as a stream of inputs to the software.

Clearly, the selection of items in the input stream used for the operational profile is guided by how the software is actually used. Often a profiler is used to determine precisely which functions in the software are exercised in "typical" uses. Many of the choices of inputs are randomly generated. For more details on this process, see books by Musa, Iannino, and Okumoto (1987) and Fenton and Pfleeger (1996).

Once the data is collected, it must be analyzed. The idea is to fit a probability distribution to the data, so that errors that will occur in the future can be predicted. The most commonly used probability distributions are the Poisson and exponential distributions. See

![](bbox=[0.305, 0.705, 0.695, 0.875])

FIGURE 6.12 A typical probability distribution for software reliability.