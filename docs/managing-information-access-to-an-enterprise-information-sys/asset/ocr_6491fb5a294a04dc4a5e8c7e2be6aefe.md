using a local gateway. For more information about using transactions when integrating, with CICS see:
http://ibm.com/developerworks/websphere/techjournal/0408_wakelin/
0408_wakelin.html

# ## Connection pooling

The connection management contract of the specification defines the roles of the resource adapter and application server when maintaining connections to the EIS. This connection enables the application server to provide efficient connection pooling. It allows the application server to deal with dead and idle connections and to reuse existing connections.

# ## Security

The security contract allows the resource adapter to use container managed security, which are easily defined using J2C JAAS authentication entries, similar to the ones used earlier in “Creating and configuring the integrated test environment” on page 115.

Security can also be achieved by leveraging the EIS systems authentication mechanism at the connection and interaction level. Depending on the EIS and the design of the interaction interface, there could be additional security provided by the resource adapter.

# ## 5.4.6 For more information

For more information about the systems and technology used for this redbook, see:

+   - CICS Transaction Gateway V5 The WebSphere Connector for CICS, SG24-6133
+   - WebSphere for z/OS V5 Connectivity Handbook, SG24-7064
+   - Java Connectors for CICS: Featuring the J2EE Connector Architecture, SG24-6401