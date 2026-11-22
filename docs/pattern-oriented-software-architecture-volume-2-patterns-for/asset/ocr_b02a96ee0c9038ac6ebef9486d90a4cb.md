# Dynamics

Asynchronous and synchronous layers in the Half-Sync/Half-Async pattern interact by passing messages via a queuing layer. We describe three phases of interactions that occur when input arrives 'bottom-up' from external event sources:

+   Asynchronous phase. In this phase external sources of input interact with the asynchronous service layer via an asynchronous event notification, such as an interrupt or signal. When asynchronous services have finished processing the input, they can communicate their results to the designated services in the synchronous layer via the queuing layer.

+   Queuing phase. In this phase the queuing layer buffers input passed from the asynchronous layer to the synchronous layer and notifies the synchronous layer that input is available.

+   Synchronous phase. In this phase the appropriate service(s) in the synchronous layer retrieve and process the input placed into the queuing layer by service(s) in the asynchronous layer.

![](bbox=[0.13, 0.47, 0.9, 0.82])

The interactions between layers and pattern participants is reversed to form a 'top-down' sequence when output arrives from services running in the synchronous layer.