
### Example

The orders made by MCHS Trading's outlet stores are accumulated in the Stores application. At the end of the trading day, they must be transmitted to the Shipping application for processing.

### Forces

- People are not always present—People cannot be relied on to always perform an activity to a fixed timetable because they may be distracted by other work. Therefore, the triggering mechanism for this problem must be automated.
- Expected conditions must be met—Information processes are implemented using particular assumptions on the location and state of the information they are working with. If these conditions are not met, the information process may appear to execute successfully but produce incorrect results.
- Volume may exceed processing capacity—When a process is triggered, if it lacks the capacity to complete its task before the next trigger occurs, there may be significant processing issues (e.g., contention for resources, locking of information collections).

### Solution

Use a SCHEDULING PROCESS to initiate the information process at the required time.

Information may be passed to the scheduling process when the information trigger is set up. This is added to the INFORMATION EVENT created by the scheduling process when it triggers the new information process. See Figure 7.4.

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_489_0.png)

Figure 7.4 Scheduled Information Trigger solution.

The numbers on the diagram refer to these notes:

- 1. An information user or an information process sets up the schedule for the triggering mechanism in a scheduling process.
- 2. Whenever the schedule requires it, the scheduling process creates a timer event and passes it to the information trigger to initiate the appropriate information process.

### Consequences

### Benefits:

- This pattern automates the initialization of regular processing.

### Liabilities:

- The scheduled information process is started independently of all other activity in the information nodes. It must be written defensively to validate that any processing that should have run before it has happened. Otherwise, it may fail to produce the correct results because, for example, the information that it should process has not been copied in the information collection it uses.

### Example Resolved

The Stores application accumulates orders into an INFORMATION COLLECTION hosted in a STAGING AREA during each trading day. There is an INFORMATION PROCESS that is scheduled to run each evening that moves the orders to the Shipping application.

### Known Uses

Scheduling information processes is a common practice in information provisioning where a batch of information must be transmitted at regular intervals. The information to send is accumulated in an information collection and the scheduled information process retrieves the information and moves it to the required destination.

### Related Patterns

The SCHEDULING PROCESS initiates the information process. This pattern is used for batched INFORMATION PROVISIONING.

## Information Service Trigger

### Context

Information processes support the activities of the organization. These activities are triggered when particular events occur. Events may occur both inside and outside of an organization, and be detected by a person or technology such as a sensor. When an event is significant to an organization, it is typical to create an information process to manage the response to the event.

### Problem

An information process needs to be triggered on a remote information node.

This situation arises when the event is detected on a different information node to where it will be processed.

### Example

The New Product Introduction information process running in MCHS Trading's Product Hub application needs to distribute new product details to the order-processing application once they have been approved.

### Forces

- Changes to the location of information—The most appropriate information node to host the information process may change over time. It is a balance between placing the information process close to the information it uses, while ensuring the information node it is hosted on has both the functionality and the capacity to support it.
- Availability of remote information nodes—Changes in the availability of information nodes impacts triggering and delivery of information.
- Volume of requests may exceed processing capacity—When a process is triggered, if the information node lacks the capacity to support the volume of triggered requests, there may be significant processing issues (e.g., contention for resources, locking of information collections, delays in information delivery).

### Solution

Trigger a local information process to use a REMOTE INFORMATION SERVICE to call the appropriate information trigger in the remote information node.

See Figure 7.5.

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_492_0.png)

Figure 7.5 Information Service Trigger solution.

The numbers on the diagram refer to these notes:

- 1. The remote information service is called.
- 2. It creates an INFORMATION PAYLOAD to hold the parameters passed to it and calls an INFORMATION REQUEST to invoke a TRIGGERING INFORMATION SERVICE. The specific information request may be:
  - EVENT INFORMATION REQUEST—When the caller does not know which process to initiate, so the decision is delegated to the triggering information service.
  - RUN PROCESS INFORMATION REQUEST—When a specific information process is to be called and the caller will wait for the process to complete in order to get its results. This is for short-running information processes that have no user interaction.
  - INITIATE PROCESS INFORMATION REQUEST—When a specific process is to be started and the caller just needs an acknowledgment that it has started successfully.
- 3. The triggering information service creates an INFORMATION EVENT from the information payload and initiates the appropriate information process, passing the event. It creates a response to the information request and returns it to the caller.

### Consequences

### Benefits

- This pattern allows information processes to be initiated on remote information nodes. The remote information service owns the decision on which information node to host the information process. It could be using a static implementation, or a dynamic lookup to locate the target information node. It also introduces the flexibility to explicitly request a particular process, or delegate the selection of the information process to the target information node.

### Liabilities:

- If the remote information node is not running, the request to run the process may be lost without special coding in the calling information node.

### Example Resolved

When the New Product Introduction information process detects that some product details have been approved, it calls a remote information service to trigger the Distribute Product Details information process in an INFORMATION BROKER. This is a type of INFORMATION DEPLOYMENT PROCESS that is the initial information process in the PARTITIONED DISTRIBUTION information flow.

### Known Uses

This approach is used in workload management systems to distribute work across a number of information nodes. It is also used in Service-Oriented Integration (SOI) to request that information processes are run by remote systems.

### Related Patterns

The WORKLOAD OFFLOAD pattern uses this approach to move work off of an overloaded information node.

## Information Change Trigger

### Context

Information processes support the activities of the organization. These activities are triggered when particular events occur. Events may occur both inside and outside of an organization, and be detected by a person or technology such as a sensor. When an event is significant to an organization, it is typical to create an information process to manage the response to the event.
