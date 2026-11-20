The EIS system process executes in the process layer, and it is exposed as a service, using a services-based architecture style. The EIS system process has a service end-point that exposes the system process as a service or even as an enterprise service. The next sections discuss the two major architecture elements of the structural view.

# EIS system process

The major architectural elements of the EIS system process include:

+   - EIS system process executes in the process layer
+   - Exposed as a service, using a services-based architecture and Web services technologies
+   - Service end-point is layered
+     - Interaction layer
+       - Request handling
+       - Response handling
+       - Security
+       - Cache
+     - Processing layer
+       - Implementation layer of the service end-point
+       - Implemented using BPEL and Business Process Choreographer
+   - Processing layer uses business delegate to delegate processing to the EIS system process
+   - EIS system process has an exception handler to handle any exceptions that either the EIS system process or any of the local or remote EIS components can potentially create. This exception handler must handle:
+     - EIS system process faults
+     - EIS system process configuration faults
+       - If the system process cannot find any configuration data for given business process
+       - Invalid configuration data or no configuration data
+     - EIS component errors (local and remote)
+       - The EIS component can potentially also have J2C connector or JDBC Connection errors
+     - General or Catch-All error handling