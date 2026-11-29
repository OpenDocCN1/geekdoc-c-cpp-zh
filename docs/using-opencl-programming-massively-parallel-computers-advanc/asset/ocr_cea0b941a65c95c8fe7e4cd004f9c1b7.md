for computing the sum of two matrices of size 1024 by 1024, there will be 1,048,576 kernel executions. In this case the problem domain of work-items is 2 dimensional. Please note that the concept of the C-loop has been replaced by the index space id. For the above vector addition problem, only one-dimensional work items index space is needed.

# 2.1.4. Work Items and Workgroups

A two-dimensional domain of workitems is shown in Fig. 2.2. Each small square is a workgroup that may have, for example, 128x128 work items. The significance of the workgroup is that it executes together. Also, work items within a group can communicate for coordination. On the other hand, work items in different workgroups can't communicate. For example, work items in work group (0,0) and (0,1) cannot communicate.

![](bbox=[0.155, 0.382, 0.845, 0.625])

Figure 2.2: OpenCL 2-D work items domain.

# 2.1.5. OpenCL Execution Model

An OpenCL program runs on a host CPU that submits parallel work to compute devices. In a data parallel case, all work items execute one kernel (a C function). In more general cases the OpenCL host program is a collection of kernels and other functions from the run time API library. The environment in which work items execute is called the context. It includes devices, memories and command queues. An OpenCL parallel execution model and context for managing compute devices is shown in Fig. 2.3.