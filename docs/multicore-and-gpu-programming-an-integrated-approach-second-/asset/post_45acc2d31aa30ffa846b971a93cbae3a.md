
./aesCUDA in_data out_data 256

This allows us to easily experiment with alternative configurations, without the need to recompile the code.

## 6.15.2.2 Version #2: Overlapping GPU communication and computation

The application at hand is one requiring the transfer of massive amounts of data across the PCIe bus. A design strategy that can effectively “hide” the communication overhead is the use of streams (see Section 6.7.5), at least as long as the target device supports concurrent kernel and memory copy executions.

The introduction of streams into the CUDA code presented in the previous section requires only small modifications to the host front-end functions rijndaelEncryptFE() and rijndaelDecryptFE(), as well as the main function. The rijndaelShutdown() is also affected but it is only of minor concern as it merely cleans up the allocated memory and destroys the stream objects.

The modification to the main function has to do with the allocation of pinned memory; otherwise we cannot achieve kernel execution and data transfer concurrently. This means that lines 115 and 129 in Listing 6.53 have to be replaced by:

## Listing 6.55: Main function modifications for allocating pinned memory.

```
// File : AES_MPI/aesCUDA.cu

cudaMallocHost(&iobuf, size);

cudaFreeHost(iobuf);
```

The remaining modifications that need to be carried out are shown below:

## Listing 6.56: Host code for launching the AES encryption kernel using streams. Only the changes from Listing 6.54 are shown. The function names remain the same, allowing the compilation of the new program without mandating any modifications to the other source code files in the project.

```
// File : AES_MPI/rijndael_host_streams.cu

static u32 *d_buffer[2] = { 0 }; // two buffers , one for each stream
static cudaStream_t str[2];

////////////////////////////////////////////////////////////
void rijndaelEncryptFE (const u32 * rk, int keybits, unsigned char *plaintext, unsigned char *ciphertext, int N, int thrPerBlock = 256)
{
    if (d_buffer[0] == NULL)
    {
        CUDA_CHECK_RETURN (cudaMalloc ((void **) &(d_buffer[0]), DEVICEMEMSIZE));
        CUDA_CHECK_RETURN (cudaMalloc ((void **) &(d_buffer[1]), DEVICEMEMSIZE));
        CUDA_CHECK_RETURN (cudaStreamCreate (&(str[0])));
        CUDA_CHECK_RETURN (cudaStreamCreate (&(str[1])));
    }

    int nrounds = NROUNDS (keybits);
    CUDA_CHECK_RETURN (cudaMemcpyToSymbol (d_rk[0], (void *) rk, RKLENGTH (keybits) * sizeof (u32)));

    // data to be encrypted are broken up into DEVICEMEMSIZE chunks
    // and sent to the device
    int dataPos;
    int whichStream = 0;
    for (dataPos = 0; dataPos < N; dataPos += DEVICEMEMSIZE)
    {
        int toSend = (N - dataPos < DEVICEMEMSIZE ? N - dataPos : DEVICEMEMSIZE); // how much data to send to the device
        int numDataBlocks = (int) ceil (toSend / 16.0);
        toSend = numDataBlocks * 16;

        // copy data to device
        CUDA_CHECK_RETURN (cudaMemcpyAsync (d_buffer[whichStream], plaintext + dataPos, toSend, cudaMemcpyHostToDevice, str[whichStream]));

        // grid calculation
        int grid = ceil (numDataBlocks * 1.0 / thrPerBlock);

        rijndaelGpuEncrypt <<< grid, thrPerBlock, 0, str[whichStream] >>> (nrounds, d_buffer[whichStream], toSend);

        // retrieve encrypted data
        CUDA_CHECK_RETURN (cudaMemcpyAsync (ciphertext + dataPos, d_buffer[whichStream], toSend, cudaMemcpyDeviceToHost, str[whichStream]));
        whichStream = !whichStream;
    }

    // wait for encryption to complete
    CUDA_CHECK_RETURN (cudaStreamSynchronize (str[0]));
    CUDA_CHECK_RETURN (cudaStreamSynchronize (str[1]));
}

//
//==============================================================
// Called to clean up memory allocation on the device
void rijndaelShutdown ()
{
    if (d_buffer[0] != NULL)
    {
        CUDA_CHECK_RETURN (cudaFree ((void *) d_buffer[0]));
        CUDA_CHECK_RETURN (cudaFree ((void *) d_buffer[1]));
        CUDA_CHECK_RETURN (cudaStreamDestroy (str[0]));
        CUDA_CHECK_RETURN (cudaStreamDestroy (str[1]));
    }
    d_buffer[0] = NULL;
    CUDA_CHECK_RETURN (cudaDeviceReset ());
}
```

The differences can be boiled down to the allocation of two separate device buffers and the construction of two streams that are fed alternating pieces of the input data. The whichStream variable is used to change the target stream in every iteration of the for-loop of lines 24–41. In order to utilize the two stream objects that are created on lines 13 and 14, the cudaMemcpy() calls are replaced with cudaMemcpyAsync() calls and the kernel invocation of line 36 carries a fourth parameter that references the target stream. The synchronization is performed only once for each stream, past the end of the for-loop on lines 43 and 44.

## 6.15.2.3 Version #3: Using a cluster of GPU machines

Having a working CUDA program from the previous sections simplifies the task of moving to a cluster solution tremendously. The design of the cluster implementation in this section follows the master–worker paradigm: extending the data breakup practiced in both rijndaelEncryptFE() functions above, a master process breaks up the input data in fixed-sized chunks and distributes them on a first-come, first-served basis to the worker nodes. The workers return the ciphertext before getting one more piece of the plaintext, etc., until all the data are encrypted.

This technique provides an easy path to load balancing; however, internode communication can no longer overlap with computation. Nevertheless, we proceed with this approach, more as a teaching aid for the techniques involved, and less as a performance improvement. This approach is convenient but it has been shown to be inferior to more elaborate partitioning attempts [14]. This issue is addressed in more detail in Chapter 11.

The only change that needs to be carried out in the code of the previous section lies in the main() function, so that communication between nodes can be orchestrated. The new main function is shown in Listing 6.57.

The protocol used for the communication between the master and worker nodes is shown in the form of a UML sequence diagram in Fig. 6.40. The protocol involves the exchange of three types of messages, as identified by their tag:

- TAG_DATA: The message carries data to be processed (coming from the master) or data that have been processed already (coming from a worker). A TAG_DATA message is always preceded by one of the other types of messages.

![](img/3bb2d26f75394d1c5a3c31f11b290faf_589_0.png)

## FIGURE 6.40 UML sequence diagram of the master-worker exchanges in the MPI-based AES implementation of Listing 6.57.

- TAG_RES: A "result" message sent by a worker that acts as a prolog to a TAG_DATA message. This message carries the offset in the output data array, where the processed data are to be deposited.
- TAG_WORK: A "work" item message that is sent by the master to a worker. This message the offset/position in the input array of the data to be processed that are subsequently sent in a TAG_DATA message.

The conversation between the master and a worker is triggered by the latter. A worker announces its availability by sending a TAG_RES message with a negative data offset (line 104). The master will then respond by sending a block of input data to the worker (lines 69 and 70). When the worker receives a work item, it calls the rijndaelEncryptFE() function (line 111) after determining the exact size of the data to be processed (line 110). This function in turn sets up and carries through a sequence of kernel invocations in order to encrypt all the input data. Once rijndaelEncryptFE() returns, the worker sends a TAG_RES followed by a TAG_DATA message (lines 112 and 113) and awaits its next assignment (line 116).

Once all the data have been assigned by the master (end of while-loop of lines 60–73), the master sends a TAG_WORK message to each worker with a negative data offset (lines 77–86), as soon as they report back with the results of their last assignment (lines 80–82). The negative data offset acts as a flag to the end of the computation (line 106).

## Listing 6.57: Main function for handling the interaction between nodes in an MPI cluster implementation of the AES encryption/decryption. Time measurement-related code is omitted for brevity.

```
// File : AES_MPI/main.cpp
// .
#define TAG_RES 0
#define TAG_WORK 1
#define TAG_DATA 2

static const int keybits = 256;

//======================================================================
int main (int argc, char *argv[])
{
  int rank;
  unsigned char *iobuf;

  int ISIZE = 0;
  FILE *f;

  int comm_size = 0;
  MPI_Status status;
  MPI_Init (&argc, &argv);
  MPI_Comm_rank (MPI_COMM_WORLD, &rank);
  MPI_Comm_size (MPI_COMM_WORLD, &comm_size);
  MPI_Request req;
  MPI_Status stat;

  if (argc < 5)
  {
    if (rank == 0)
    fprintf (stderr, "Usage: %s inputfile outputfile \n"
    "workitemSize threadsPerBlock\n", argv[0]);

    exit (1);
  }

  //encryption key
  unsigned char key[32] = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12,
  13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27,
  28, 29, 30, 31, 32 };
```
