synchronization overhead due to high latency access to global resources such as shared memory, synchronization objects, or connection context information³.

Existing studies have generally selected a single task-based or message-based process architecture and studied it in isolation. Moreover, these studies have been conducted on different OS and hardware platforms, using different protocol stacks and implementation techniques, which makes it difficult to meaningfully compare results. In this paper, we describe the design and implementation of an object-oriented framework that supports controlled experiments with several alternative parallel process architectures. The framework consists of a number of relevant controlling factors (such as protocol functionality, network communication strategies, application traffic characteristics, and network interfaces), which enables precise measurement of the performance impact of using different process architectures to parallelize communication protocol stacks. This paper reports the results of systematic, empirical comparisons of the performance of several message-based and task-based process architectures implemented on a widely-available shared memory multiprocessor platform.

The paper is organized as follows: Section 9.2 outlines the two fundamental process architectures and classifies related work accordingly. Section 9.3 describes the key components in our object-oriented framework; Section 9.4 examines empirical results from experiments performed using the framework; and Section 9.5 presents concluding remarks.

# 9.2. ALTERNATIVE PROCESS ARCHITECTURES

Figure 9.1 (1) illustrates the following basic elements of a process architecture:

+   - Data messages and control messages – which are sent and received from one or more applications and network devices
+   - Protocol tasks – which are the units of protocol functionality that process the control messages and data messages
+   - Processing elements (PEs) – which execute protocol tasks

There are two fundamental types of process architectures that structure these basic elements in different ways:

+   - Task-based process architectures – which bind one or more PEs to protocol processing tasks (shown in Figure 9.1 (2)). In this architecture, tasks are the active elements, whereas messages processed by the tasks are the passive elements.
+   - Message-based process architectures – which bind the PEs to the control and data messages received from applications and network interfaces (shown in Figure 9.1 (3)). In this architecture, messages are the active elements, whereas tasks that process the messages are the passive elements.