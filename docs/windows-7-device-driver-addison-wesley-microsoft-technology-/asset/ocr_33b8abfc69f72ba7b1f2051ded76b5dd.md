A driver typically creates one or more I/O queues, each of which can accept one or more types of requests. The driver configures the queues when it creates them. For each queue, the driver can specify:

+   - The types of requests that are placed in the queue.
+   - The power management options for the queue.
+   - The dispatch method for the queue, which determines whether the framework calls the driver to dispatch a request or whether the driver calls the framework to dispatch a request. The dispatch method also determines whether the driver services multiple requests from the queue at a given time.
+   - Whether the queue accepts read and write requests that have a zero-length buffer.

A driver can have any number of queues, which can all be configured differently. For example, a driver might have a parallel queue for read requests and a sequential queue for write requests.

Although a request is in a queue and has not yet been presented to the driver, the queue is considered the “owner” of the request. After the request has been dispatched to the driver, it is “owned” by the driver. Internally, each queue object keeps track of which requests it owns and which requests it has dispatched to the driver. A driver can forward a request from one queue to another by calling a method on the request object.

# 3.6.1 Dispatch Type

A queue’s dispatch type determines how and when I/O requests are delivered to the driver and, as a result, whether multiple I/O requests from a queue are active in the driver at one time. Drivers can control the concurrency of I/O requests by configuring the dispatching method for their queues. UMDF supports three dispatching types:

+   - **Sequential**—A queue that is configured for sequential dispatching delivers I/O requests to the driver one at a time. The queue does not deliver another request to the driver until the previous request has been completed or forwarded to another queue.
+   - **Parallel**—A queue that is configured for parallel dispatching delivers I/O requests to the driver as soon as possible, whether or not another request is already active in the driver.