# 5.3.2 System architecture

The Internet Trading System is a J2EE application component which includes BPEL processes that are running in the Business Process Container, JSPs, and EJB. This scenario concentrates on the business process that is implemented using BPEL and its associated system processes.

The Internet Trading System runs in the WebSphere Business Integration Server Foundation application server space. The trading system BPEL process executes requests on the CICS system via the J2C resource adapter. The resource adapter is configured to make calls to the CICS system through the CICS Transaction Gateway that is running on a z/OS system.

The application is running on WebSphere Business Integration Server Foundation with the resource adapter. The CICS system is on a z/OS platform that is internal to the company. Figure 5-2 shows the components of the system.

![](bbox=[0.27, 0.38, 0.71, 0.61])

Figure 5-2 System view of components

The trade shares business component makes a request on the system process requesting the company list information. The system process makes a service call on the CICS resource adapter exposed as a service. The GetCompanyList operation is invoked via a partner link in the system process, and the results are returned to the trade shares business process.