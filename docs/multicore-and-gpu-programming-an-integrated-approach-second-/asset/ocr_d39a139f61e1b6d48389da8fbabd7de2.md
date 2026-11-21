stored is non-deterministic, as this is a data race. If, however, the writes are done to different parts of the same 32-bit word, there is no conflict and no data race. For example, the testShared kernel below will not report an error when the check is conducted on lines 16-21:

```
// File : sharedMemoryTest.cu
__global__ void testShared () // assuming 256-thread ID block
{
    __shared__ unsigned char count[256]; // one byte per element
    int myID = threadIdx.x;
    count[myID]=0; // shared memory initialization
    __syncthreads ();

    for(int i=0;i<100;i++)
        count[myID]++; // four threads write to different parts of
        the 32-bit word
    __syncthreads ();

    // check for discrepancies
    if (myID==0)
    {
        for(int i=0;i<256;i++)
        if(count[i]!=100)
        printf ( "Error at %i\n", myID);
    }
}
//
__global__ void testShared2 () // assuming 256-thread ID block
{
    __shared__ int count[64]; // 32-bits per element
    int myID = threadIdx.x;
    if (myID<64) count[myID]=0;
    __syncthreads ();
    for(int i=0;i<100;i++)
        count[myID / 4]++; // four threads write to the same 32-bit
        word
    __syncthreads ();
    if (myID==0)
    {
        for(int i=0;i<64;i++)
        if(count[i]!=400)
        printf ( "Error 2 at %i (%i)\n" , i, count[i]);
    }
}
```