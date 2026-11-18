network may result in poor overall performance. Thus it is crucial to make the right decision by knowing whether the network communication overheads outweighs the performance gained by offloading the computation.

As long as our offloading framework is highly network dependent, it is essential that our system is able to recover from network failures. The offloading procedure determines if the network or OpenCL execution fails. For example, the server might experience some network disconnection. In that case, the client contacts the manager and query a new device. The client then restarts the offloading procedure with the new compute device.

Finally, at the end of the execution, the host program reads the output buffer. In the case of a remote execution, the read is performed on the OpenCL server, which then forwards the output data through the network to the OpenCL client.

**OpenCL Server:** The OpenCL Server provides access to its computing resources while ensuring isolation for objects that come from different OpenCL programs.

The OpenCL Server is in charge of listening network communications from clients. Once it accepts a client connection, it creates a service thread to serve this client. Then the service thread listens to the offloading requests from the client, and invokes corresponding native OpenCL APIs to execute the OpenCL program. At the end of the execution, the buffer is read and forwarded to the client.

**OpenCL Manager:** The OpenCL manager allocates compute devices to the clients. Each time a client contacts the manager and queries a device, the manager checks its list of available devices and selects the most suitable one according to the predicted network operation time and kernel execution time on this device.

Suppose a client offloads an OpenCL program p to a compute device d. Let T_network(p, d) be the network operation time to transfer p's data to and from d, and T_exe(p, d) be the execution time of p on d. The total T_total(p, d) will be the sum of T_network(p, d) and T_exe(p, d), as in Equation 1.

$T_{total}(p, d) = T_{network}(p, d) + T_{exe}(p, d)$ (1)

When a client requests a compute device from the manager to offload an OpenCL program p, the manager's objective is to select a compute device with minimum T_total(p, d). To achieve this, for each compute device d, the manager estimates its T_network(p, d) and T_exe(p, d), and sums them up to get the estimated T_total(p, d). Then the manager returns to the client the compute device with the minimum estimated T_total(p, d).

In our approach, the estimated T_network(p, d) is the kernel data transfer time to and from the compute device d. The reason that we do not consider the time to transfer kernel code is that it is usually smaller than 1 KB, which take very short time to transfer under normal network speed. That is, we ignore the time spent on transferring kernel source.

Furthermore, if the compute device d is located on the client itself, the estimated T_network(p, d) is 0 because the client does not have to transmit or receive the kernel data through the network. Thus the only cost is the time spent to execute p on d.