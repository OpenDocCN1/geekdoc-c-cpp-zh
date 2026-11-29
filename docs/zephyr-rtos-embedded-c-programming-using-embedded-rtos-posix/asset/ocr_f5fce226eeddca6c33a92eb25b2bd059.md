A pseudocode snippet illustrating two-way data communication follows here:

```
tClientTask()
{
    ...
    Send message to server's requests message queue
    Acquire binary semaphore
    ...
}
tServerTask()
{
    ...
    Receive message from server's responses message queue
    Release binary semaphore
    ...
}
```

# Pipes

Pipes are kernel objects provided by operating systems such as Unix/Linux and Windows and, also, Zephyr RTOS. A pipe implements a mechanism for unidirectional stream-oriented data exchange. A pipe is associated with two descriptors: one for the reading end and one for the writing end. Data is held (buffered) in the pipe as an unstructured byte stream and read from the pipe in FIFO (first in, first out) order. Synchronizing of the reader and writer process involves the reader process blocking when the pipe is empty and the writer process blocking when the pipe is full. In contrast to a message queue, the data in a pipe is not structured, and there is no mechanism for prioritizing data in a pipe. Schematically the architecture of a pipe is like that shown in Figure 2-10.