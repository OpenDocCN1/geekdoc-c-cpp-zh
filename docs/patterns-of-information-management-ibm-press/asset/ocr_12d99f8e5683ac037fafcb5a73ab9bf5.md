Figure 5.47 Schematic of a queue manager node.

The numbers on the diagram in Figure 5.47 refer to these notes:

+   1. The queue manager is started and stopped through the INFORMATION NODE MANAGEMENT PROCESS.
+   2. Either an INFORMATION QUEUING PROCESS or an INFORMATION BROADCASTING PROCESS receives an information payload that must be safely delivered.
+   3. The information payload is passed to a local information service that represents a queue.
+   4. The information service stores the information payload.
+   5. The result of storing the information payload triggers an attempt to deliver it to the intended recipient(s).
+   6. The intended recipient could be registered with the queue manager, providing the queue manager with an information service to call to deliver the information payload.