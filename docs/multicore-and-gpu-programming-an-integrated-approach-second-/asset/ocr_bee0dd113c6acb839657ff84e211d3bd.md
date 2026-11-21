This is a non-blocking function that returns immediately. The resources associated with the stream will be released when all its pending operations are complete. For synchronization purposes one should use the cudaStreamSynchronize() call:

```
cudaError_t cudaStreamSynchronize (cudaStream_t stream) ; // ->
Stream identifier
```

In the following example, two streams are used to coordinate two sequences involving a host-to-device data transfer, a kernel invocation, and a device-to-host results transfer:

```
// File : streamTest.cu

cudaStream_t str[2];
int *h_data[2], *d_data[2];
int i;

for(i=0;i<2;++i)
{
    cudaStreamCreate(&(str[i]));
    h_data[i] = (int *)malloc(sizeof(int) * DATASIZE);
    cudaMalloc((void **)&d_data[i], sizeof(int) * DATASIZE);

    // initialize h_data[i]...

    cudaMemcpyAsync(d_data[i], h_data[i], sizeof(int) * DATASIZE, ->
        cudaMemcpyHostToDevice, str[i]);

    doSmt <<< 10, 256, 0, str[i] >>> (d_data[i]);
    cudaMemcpyAsync(h_data[i], d_data[i], sizeof(int) * DATASIZE, ->
        cudaMemcpyDeviceToHost, str[i]);
}

cudaStreamSynchronize(str[0]);
cudaStreamSynchronize(str[1]);
cudaStreamDestroy(str[0]);
cudaStreamDestroy(str[1]);

for(i=0;i<2;++i)
{
    free(h_data[i]);
    cudaFree(d_data[i]);
}
```

The blocking calls of lines 22 and 23 ensure that by the time we get to free the allocated memory (loop of lines 27–31), all pending commands in our two streams have been completed.

There are two significant problems with the above listing. First, on devices that do support bi-directional transfers from and to the device, the host data must be on page-locked memory. This means that the copy of line 19 for str[0] and the copy