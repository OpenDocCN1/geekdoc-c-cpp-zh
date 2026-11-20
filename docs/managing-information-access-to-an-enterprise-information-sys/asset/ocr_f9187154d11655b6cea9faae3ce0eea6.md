time without compromising the consumer's ability to interact with the service. This results in a loosely coupled system, allowing a more flexible re-configuration for an integration of the services in question as well as ease of maintaining software systems.

+   - Web services are composable.
+   
+   Simple Web services can be aggregated to form complex Web services either through workflow techniques or by invoking lower-layer Web services from a Web service implementation. This composition is made possible and easier because Web services are modular, coarse-grained units.

# BPEL4WS

BPEL4WS is the notation for Business Process Execution Language for Web Services (BPEL4WS). It was first specified in July 2002 by BEA, IBM, Microsoft, SAP, and Siebel to combine XLANG and WSFL, approaches that were described previously by Microsoft and IBM respectively. BPEL4WS aims to provide a language that formally specifies business processes that are based on Web services, thus extending the Web services interaction model to support business processes.

At the time of this writing, the latest release of the specification is version 1.1, which was submitted to the OASIS standards group in May 2003. A copy of the standard is available at: http://www.ibm.com/developerworks/webservices/library/ws-bpel/

Support for BPEL4WS at the time of this writing is emerging in some products and technology previews. IBM provides BPWS4J as a runtime engine for WebSphere Application Server and Apache Tomcat. The BPWS4J toolkit also includes a development tool which can be downloaded from: http://www.alphaworks.ibm.com/tech/bpws4j

# JCA

J2EE Connector Architecture (JCA) is part of the J2EE 1.3 specification. It defines an open, portable standard that allows J2EE applications to access resources in diverse, heterogeneous EIS systems. These EIS systems include Enterprise Resource Planning (ERP), mainframe transaction processing systems (such as IBM CICS), non-relational databases, and legacy applications. JCA achieves this portability by providing a set of Java interfaces that are scalable and secure and that provide transactional support.

From the EIS vendors' perspective, the JCA specification allows an EIS vendor to provide a standard resource adapter for its EIS. This resource adapter plugs into an J2EE application server to provide connectivity between the J2EE application running on the application server and the target EIS systems. So, a