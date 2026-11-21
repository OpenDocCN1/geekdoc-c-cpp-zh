![](bbox=[0.163, 0.122, 0.773, 0.408])

**FIGURE 6.33**
A sample screenshot of Nsight Systems, inspecting the output of a profile session.

In most applications a 16-GPU beast will probably be enough to satisfy the most demanding applications. However, such a machine requires a substantial investment. Most institutions rely on intranets of GPU-equipped machines or cloud-provisioned GPU clusters.

Mastering the power of these systems requires the use of MPI (see Chapter 5) for communication purposes. MPI is designed to essentially transfer data between host buffers, making the transfer of data residing in GPU memory space a problem. There are two possible solutions, based on whether MPI is CUDA-aware or not:

+   (i) **MPI is not CUDA-aware**: Data are explicitly transferred from the device to the host before making the desired MPI call. On the receiving side these actions have to be repeated in reverse.

+   (ii) **MPI is CUDA-aware**: MPI can access device buffers directly, hence pointers to device memory can be used in MPI calls. An example of a CUDA-aware MPI implementation is OpenMPI.

To illustrate the differences between the two approaches, Listing 6.43 shows a modified version of a ping-pong program that is typically used to gauge the communication characteristics in MPI installations.

Listing 6.43: A variation of an MPI ping-pong program, where the source and destination buffers are in GPU memory, without MPI being aware of this.

```
// File : ping_pong.cu
...
char *d_data; // allocate host and device memory
```