# Figure 11.5 Reading analog inputs.

![](bbox=[0.15, 0.14, 0.75, 0.38])

# 11.10 Using a Queue as a Counting Semaphore

A message queue can be used as a counting semaphore by initializing and loading a queue with as many non-NULL pointers [(void *)1 works well] as resources are available. A task requesting the semaphore calls OSQPend() and releases the semaphore by calling OSQPost(). Listing 11.10 shows how this process works. You can use this technique to conserve code space if your application only needs counting semaphores and message queues (you then have no need for the semaphore services). In this case, set OS_SEM_EN to 0 and only use queues instead of both queues and semaphores. Note that this technique consumes a pointer-sized variable for each resource that the semaphore is guarding and requires a queue control block. In other words, you are sacrificing data space (i.e. RAM) in order to save code space. Also, message queue services are slower than semaphore services. This technique is very inefficient if your counting semaphore (in this case, a queue) is guarding a large amount of resources (because you would need a large array of pointers).