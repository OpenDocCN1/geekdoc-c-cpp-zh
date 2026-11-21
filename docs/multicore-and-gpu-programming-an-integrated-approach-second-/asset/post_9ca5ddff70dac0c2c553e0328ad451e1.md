
![](img/3bb2d26f75394d1c5a3c31f11b290faf_554_0.png)

### FIGURE 6.31: A sample screenshot of Nvidia's Visual Profiler in action.

```
$ nsys profile -c cudaProfilerApi -o log ./fooProg sample.pgm
# Or for full program profiling
$ nsys profile -o log ./fooProg sample.pgm
```

The outcome is a .log.qdrep file that can be inspected as shown in Fig. 6.33. The benefit of using the GUI front-end is that it can automatically run the application multiple times and collect statistics.

## 6.14 CUDA and MPI

A GPU can be a formidable tool for speeding up a computation. So, it is only natural to expect that we could do more and we could go further by employing multiple GPUs. Nvidia's NVLink and NVSwitch technologies allow up to 16 GPUs to be interlinked in a fully connected topology. CUDA allows the transfer of data directly between the memories of NVLink-connected GPUs (see Section 6.7.4.2 on unified memory) and cooperative groups allow kernel launches across multiple devices.

If, on the other hand, someone desires to use the GPUs in a multi-GPU system individually, the cudaSetDevice() function can be used to specify the target device:

![](img/3bb2d26f75394d1c5a3c31f11b290faf_555_0.png)

### FIGURE 6.32: Nvidia Compute screenshots: (1) Initial dialog. Selecting “Quick Launch” allows the user to enter the application-to-be-profiled information in (2). The “Command Line” textbox in (2) contains the command that will be executed upon pressing “Launch.” (3) Profiling results and analysis.

```
cudaError_t cudaSetDevice (int device); // device is a number between 0 and the number_of_GPUs - 1
```

![](img/3bb2d26f75394d1c5a3c31f11b290faf_556_0.png)

### FIGURE 6.33: A sample screenshot of Nsight Systems, inspecting the output of a profile session.

In most applications a 16-GPU beast will probably be enough to satisfy the most demanding applications. However, such a machine requires a substantial investment. Most institutions rely on intranets of GPU-equipped machines or cloud-provisioned GPU clusters.

Mastering the power of these systems requires the use of MPI (see Chapter 5) for communication purposes. MPI is designed to essentially transfer data between host buffers, making the transfer of data residing in GPU memory space a problem. There are two possible solutions, based on whether MPI is CUDA-aware or not:

- (i) **MPI is not CUDA-aware**: Data are explicitly transferred from the device to the host before making the desired MPI call. On the receiving side these actions have to be repeated in reverse.
- (ii) **MPI is CUDA-aware**: MPI can access device buffers directly, hence pointers to device memory can be used in MPI calls. An example of a CUDA-aware MPI implementation is OpenMPI.

To illustrate the differences between the two approaches, Listing 6.43 shows a modified version of a ping-pong program that is typically used to gauge the communication characteristics in MPI installations.

### Listing 6.43: A variation of an MPI ping-pong program, where the source and destination buffers are in GPU memory, without MPI being aware of this.

```
// File : ping_pong.cu
...
char *d_data; // allocate host and device memory
unique_ptr<char[]> h_data;
cudaMalloc ((void **)&d_data, MAX_MESG);
h_data = make_unique<char[]>(MAX_MESG);

if (rank == 0)
{
    for (int mesg_size = 0; mesg_size <= MAX_MESG; mesg_size += 1000)
    {
        start_time = MPI_Wtime ();
        for (int i = 0; i < REP; i++)
        {
            // get data from device
            cudaMemcpy (h_data.get(), d_data, mesg_size, cudaMemcpyDeviceToHost);
            // send it to other host
            MPI_Send (h_data.get(), mesg_size, MPI_CHAR, 1, tag, MPI_COMM_WORLD);
            // wait to collect response
            MPI_Recv (h_data.get(), MAX_MESG, MPI_CHAR, 1, MPI_ANY_TAG, MPI_COMM_WORLD, &status);
            // filter-out end tag
            cudaMemcpy (d_data, h_data.get(), mesg_size, cudaMemcpyHostToDevice);
        }

        end_time = MPI_Wtime ();
        printf ("%i %f\n", mesg_size, (end_time - start_time) / 2 / REP); // REP
    }

    tag = END_TAG;
    MPI_Send (h_data.get(), 0, MPI_CHAR, 1, tag, MPI_COMM_WORLD);
}
else
{
    while (1)
    {
        // get message
        MPI_Recv (h_data.get(), MAX_MESG, MPI_CHAR, 0, MPI_ANY_TAG, MPI_COMM_WORLD, &status);
        // filter-out end tag
        if (status.MPI_TAG == END_TAG)
            break;

        // get size of message and sent it to the device
        MPI_Get_count (&status, MPI_CHAR, &mesg_size);
        cudaMemcpy (d_data, h_data.get(), mesg_size, cudaMemcpyHostToDevice);
        // get response from the device
        cudaMemcpy (h_data.get(), d_data, mesg_size, cudaMemcpyDeviceToHost);
        // and send it back
        MPI_Send (h_data.get(), mesg_size, MPI_CHAR, 0, tag, MPI_COMM_WORLD);
    }
}
```

The above program can be compiled with a single command using the nvcc compiler driver, just by including the MPI dynamic library (-lmpi) and specifying the location of the corresponding include files (e.g., -I/usr/include/mpi):

```
$ nvcc ping_pong.cu -lmpi -I/usr/include/mpi -o ping_pong
```

The explicit movement between host and device buffers is clear on lines 16, 22, 44, and 47. The program does not do anything particularly useful, as it is only meant to report the time it takes for the exchange to take place.

The second solution entails the use of 64-bit operating systems for the host and the use of 64-bit compilation mode for the device (affecting memory pointers), so that UVA can be enabled. UVA uses 64-bit addressing (actually 49 bits are used on AMD64 architectures) to unify the address space of the host along with the address spaces of any CUDA devices in the system. The value of a memory pointer can then be used to deduce exactly where the corresponding data reside (host or device and on which device). A CUDA-aware MPI implementation can then proceed to perform the transfer from a device to an MPI buffer, saving at least one memory copy on the sending and one memory copy on the receiving side.

The ping-pong implementation for a CUDA-aware MPI is shown in Listing 6.44 (it can be compiled via an identical nvcc command-line as the program of Listing 6.43).

### Listing 6.44: A variation of an MPI ping-pong program for device data, where MPI is CUDA-aware and UVA is enabled.

```
// File : ping_pong_CUDAaware.cu
 ...
 char *d_data;
 cudaMalloc ((void **) &d_data, MAX_MESG);
 if (rank == 0)
 {
 for (int mesg_size = 0; mesg_size <= MAX_MESG; mesg_size += 1000)
 {
 start_time = MPI_Wtime ();
 for (int i = 0; i < REP; i++)
 {
 // send data to other host
 MPI_Send (d_data, mesg_size, MPI_CHAR, 1, tag, MPI_COMM_WORLD);
 // wait to collect response
 MPI_Recv (d_data, MAX_MESG, MPI_CHAR, 1, MPI_ANY_TAG, MPI_COMM_WORLD, &status);
 }
 end_time = MPI_Wtime ();
 printf ("%i %f\n", mesg_size, (end_time - start_time) / 2 / REP);
 }
 tag = END_TAG;
 MPI_Send (d_data, 0, MPI_CHAR, 1, tag, MPI_COMM_WORLD);
 }
 else
 {
     while (1)
     {
     // get message
     MPI_Recv (d_data, MAX_MESG, MPI_CHAR, 0, MPI_ANY_TAG, MPI_COMM_WORLD, &status);
     // filter-out end tag
     if (status.MPI_TAG == END_TAG)
     break;
     // get size of message and sent it to the device
     MPI_Get_count (&status, MPI_CHAR, &mesg_size);
     // send response back
     MPI_Send (d_data, mesg_size, MPI_CHAR, 0, tag, MPI_COMM_WORLD);
     }
 }
```

Obviously, the second one is the method of choice, given the benefits of having a simpler program logic and streamlining any required memory copies. The striking difference between Listing 6.44 and 6.43 is the absence of a host buffer and the passing of device pointers directly to MPI_Send and MPI_Recv functions (lines 66, 68, 83, and 92).

The details of how a CUDA-aware MPI implementation will behave upon request to operate on a data buffer depend to a large degree on the compute capability of the device. Since 2010, Nvidia has introduced a set of technologies, collectively referred to as GPUDirect, that provide the following:

- Faster communication with network and storage devices: By using pinned memory, the CUDA driver and third-party device drivers can share a buffer, eliminating the need to make an extra copy of the data.
