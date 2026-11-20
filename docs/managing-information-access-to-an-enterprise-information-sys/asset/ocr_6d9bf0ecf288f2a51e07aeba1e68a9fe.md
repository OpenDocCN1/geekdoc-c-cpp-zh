+   - Bi-directional

The adapters have the ability to both send information to the EIS and to retrieve events from the EIS. The process of sending information to the EIS is referred to as _request processing_. Processing a request from an integration broker or a client service to perform an operation in the EIS. _Event notification_ is the retrieval of changes and updates in an EIS component and propagating these changes to an integration broker or client service.

+   - Multi-threaded request processing

Typically, an adapter is multi-threaded during request processing. Thus, the adapter can handle multiple simultaneous requests to perform different operations on the EIS, allowing for scalability and better performance.

There are two distinct type of adapters:

+   - Application adapters

+   - Technology adapters

These two types of adapters allow integration with legacy applications, mainframe systems, and different technologies. The application adapters provide for integration through the use of the EIS-specific API. These EIS include SAP; PeopleSoft, i2, JD Edwards, Siebel, and Oracle Applications. The technology adapters provide integration using standard technologies such as JDBC, JMS, and Web services. The technology adapters include JDBC for relational database, JText for text files, and Web services for service integration to WebSphere Business Integration.

For a complete listing of available adapters, see:

http://www.ibm.com/software/integration/wbiadapters

The adapters typically include an object discovery component that allows for metadata introspection and business object creation. Metadata introspection is the process of retrieving information about the data, program objects, or processes in an EIS.

# ## 8.2 Adapter-based integration

Integration using WebSphere Business Integration Adapters can be accomplished by using an integration broker or a client service to initiate requests or to accept events from the adapter. Through the use of the adapter framework, the broker or client can integrate with different enterprise applications using multiple WebSphere Business Integration Adapters.