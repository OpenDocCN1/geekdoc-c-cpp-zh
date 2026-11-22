![](bbox=[0.105, 0.105, 0.925, 0.505])

Figure 5.35 Schematic of a typical information node.

The numbers on the diagram refer to these notes:

+   1. An infrastructure operator has user interfaces and command-line capability to manage the information node (through the information node management process); to schedule information processes for later, or periodic, execution (through the SCHEDULING PROCESS) and run any other locally hosted information processes they have permission to use.
+   
+   2. Other types of information users are also interacting through user interfaces with information processes running on the information node.
+   
+   3. The information processes are accessing information through information services.
+   
+   4. The LOCAL INFORMATION SERVICES provide interfaces to the information collections hosted on the local information node.
+   
+   5. The REMOTE INFORMATION SERVICES call INFORMATION REQUESTS to connect to information services on other information nodes.
+   
+   6. When a local information collection is changed, it may be configured with an INFORMATION CHANGE TRIGGER that initiates an information process locally. This new process may simply call a REMOTE INFORMATION SERVICE to notify another