# Consequences

# Benefits:

+   - Activities or events prior to the scheduled process can be consolidated, ensuring that specific sequences are handled or outside changes are incorporated.

+   - Scheduling may potentially reduce the cost of running specific processes by reducing frequency of occurrence.

# Liabilities:

+   - Scheduling introduces latency into an information supply chain, which may result in missed opportunities.

# Example Resolved

MCHS Trading introduces a scheduling process to run invoice generation once per day after daily shipments are complete. This allows MCHS Trading to achieve tighter control over invoice processing and more accurate invoices, improving customer satisfaction.

# Known Uses

Scheduling is used to initiate processing that must be performed at regular intervals. Most ETL platforms and application servers incorporate some form of scheduler for this purpose. The scheduling may be part of some polling logic, looking for work to do, or as a means to initiate new processing.

# Related Patterns

The scheduling process creates SCHEDULED INFORMATION TRIGGERS. It is used to initiate other information processes, such as an INFORMATION DEPLOYMENT PROCESS or an INFORMATION EVER-GREENING PROCESS. It is found in many kinds of INFORMATION NODES and is operated typically by an INFRASTRUCTURE OPERATOR.

# Summary of Information Processes

Information processes are the means by which information changes. They are responsible for the transformation of information as it is received by the organization, the recording of activities within the organization, and the production of information outputs (or products). There are many kinds of information processes and our patterns have tried to reflect the different ways that an organization's information is maintained. The chapter started with the business processes that are directly supporting the organization's lines of business (LOBs). Then it covered those processes that manage the quality of information, the processes that copy and transform information