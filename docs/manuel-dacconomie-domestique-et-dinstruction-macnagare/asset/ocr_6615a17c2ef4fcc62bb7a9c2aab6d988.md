# Using WSRM with Multiple Database Engine Instances

Windows System Resource Manager (WSRM), shown in Figure 2-16, enables you to allocate system resources to specific processes such as different Database Engine instances. This enables you to allocate processor resources to different instances, something you cannot do with Resource Governor because Resource Governor works on a per-instance basis only.

![](bbox=[0.135, 0.295, 0.69, 0.6])

FIGURE 2-16 Windows System Resource Manager (WSRM)

You can install WSRM on computers running the Windows Server 2008 and Windows Server 2008 R2 operating systems. WSRM allows you, to manage processor resources by using percent CPU targets or processor affinity rules. Microsoft recommends not using CPU affinity management through WSRM and instead using Database Engine processor affinity. You can, however, use percentage-based resource management, which is useful in situations when a host has access to only a single processor, such as when you deploy multiple instances of the SQL Server Database Engine in a virtual machine.

When you configure percent CPU targets, you allocate a minimum CPU percentage by using one of the following methods:

+   - **Equal Per Process** CPU bandwidth is divided evenly across matched processes. This management rule does not allow suballocation.