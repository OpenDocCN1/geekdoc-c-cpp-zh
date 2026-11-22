In our e-commerce system a management application initiator can create ACTs that are indices into a table of completion handlers, or are simply direct pointers to completion handlers. To a management agent service, however, the ACT is simply an opaque value that it returns unchanged to the management application initiator.

The following class diagram illustrates the participants of the Asynchronous Completion Token pattern and the relationships between these participants:

![](bbox=[0.05, 0.32, 0.95, 0.48])

# Dynamics

The following interactions occur in the Asynchronous Completion Token pattern:

+   - Before invoking an asynchronous operation on a service, the initiator creates the ACT that identifies the completion handler it associates with the operation.
+   - When invoking an operation on the service, the initiator passes the ACT to the service.
+   - The initiator can continue invoking other operations or processing responses while the service executes its asynchronous operation.
+   - When the asynchronous operation completes, the service sends a response to the initiator that contains the original ACT. The initiator uses the ACT to demultiplex to a completion handler that performs application-specific processing upon the response of the asynchronous operation.