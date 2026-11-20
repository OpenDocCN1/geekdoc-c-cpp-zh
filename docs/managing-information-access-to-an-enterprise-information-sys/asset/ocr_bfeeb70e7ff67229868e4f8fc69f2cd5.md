The levels of EIS integration should not be seen as levels of maturity or technical capabilities of any particular organization. The levels illustrate the different styles for EIS integration and set the scene for the architecture that we propose in this redbook.

Table 2-1 gives a description for the logical layers that the diagrams in this redbook use.

# Table 2-1 EIS integration architecture layer descriptions

| Layer | Description |
| :--- | :--- |
| Application | Represents the business-facing solution which consumes services from one or more providers and integrates those solutions into the application- or channel-specific business processes or presentations. |
| Process | Where enterprise business processes are exposed as services that can be used by applications or other enterprise business processes. Enterprise processes are exposed using a service-based architecture style. The process layer can contain:
- Enterprise business processes
  - Create and maintain customer
  - Buy and sell stock
  - And so on
- System processes
  - EIS connectivity process
  - Security service
- Utility processes |
| Components | The various components that support the implemented processes, the business objects, and their implementations. |
| EIS | Back-end data processing or transactions systems. |

# Level 1, application to EIS

Before the J2C specification was created many project teams used the Common Connector Framework (CCF) from IBM to integrate with back-end systems. In some instances, developers created their own legacy frameworks using sockets and proprietary protocols between their applications and a corporate back-end system.