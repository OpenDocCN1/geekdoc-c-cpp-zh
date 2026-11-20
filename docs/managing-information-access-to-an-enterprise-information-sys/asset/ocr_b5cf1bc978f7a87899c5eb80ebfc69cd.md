![](bbox=[0.265, 0.09, 0.75, 0.375])

# Figure 6-5 Component model for Stock Broker EIS Integration

The system process was introduced to de-couple the business process from technical details of the EIS service implementation, that means no EIS service should be directly called from a business process. In the stock trade scenario, The Trader system process has basically three tasks to fulfill:

+   1. Validate the service request by checking context and business object that are passed.
+   2. Decide which service to call, either directly call an EIS service or route through the EIS component.
+   3. Log the request for auditing purposes.

Figure 6-6 on page 139 shows the activity diagram describing the system process. The first activity in the process is the validation of the request data and the final activity is the logging for audits. The core of the process is the decision of which EIS service to invoke. Based on context information, a decision is made whether to call the EIS service directly or to call the EIS component. The actual decision criteria is the location of the EIS system. If the system is located in the same data center, the service is called directly and data transformations have to be performed before and after the service invocation. If the EIS system is remote, then the system process calls the EIS component that is located close to the EIS system. Here, the integration building block using JMS is used and the Trader EIS service is invoked via JMS and the MOM infrastructure.

Data transformations are required if the EIS service is called directly because the system process and its service interface operate on business objects. In the stock trade scenario, the Trader system process receives a StockOrder business