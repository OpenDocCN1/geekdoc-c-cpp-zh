Completion. In this phase the result, if any, is stored in the future and the active object's scheduler returns to monitor the activation list for runnable method requests. After a two-way method completes, clients can retrieve its result via the future. In general, any clients that rendezvous with the future can obtain its result. The method request and future can be deleted explicitly or garbage collected when they are no longer referenced.

![](bbox=[0.03, 0.26, 0.95, 0.7])

# Implementation

Five activities show how to implement the Active Object pattern.

+   1 Implement the servant. A servant defines the behavior and state being modeled as an active object. In addition, a servant may contain predicate methods used to determine when to execute method requests.

+   For each remote consumer in our gateway example there is a consumer handler containing a TCP connection to a consumer process running on a remote machine. Each consumer handler contains a message queue modeled as an active object and implemented with an MQ_Servant. This active object stores messages passed from sup-