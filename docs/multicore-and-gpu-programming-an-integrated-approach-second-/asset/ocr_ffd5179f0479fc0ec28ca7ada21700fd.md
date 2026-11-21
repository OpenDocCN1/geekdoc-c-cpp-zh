```
// myCallBack (cudaStream_t stream, cudaError_t status, void ** userData)
{
    float *t = (float *) userData;
    clock_t x = clock();
    *t = x*1.0/CLOCKS_PER_SEC;
}
// main (int argc, char **argv)
{
    int iter = atoi (argv[1]);
    int step = atoi (argv[2]);
    cudaStream_t str;
    int *h_data, *d_data;
    int i, dataSize;
    cudaStreamCreate(&str);
    cudaMallocHost ((void **) &h_data, sizeof (int) * MAXDATASIZE);
    cudaMalloc ((void **) &d_data, sizeof (int) * MAXDATASIZE);
    for (i = 0; i < MAXDATASIZE; i++)
        h_data[i] = i;
    float t1, t2;
    cudaStreamAddCallback (str, myCallBack, (void *) &t1, 0);
    for (dataSize = 0; dataSize <= MAXDATASIZE; dataSize += step)
    {
        for (i = 0; i < iter; i++)
        {
            cudaMemcpyAsync (d_data, h_data, sizeof (int) * dataSize, cudaMemcpyHostToDevice, str);
        }
        cudaStreamAddCallback (str, myCallBack, (void *) &t2, 0);
        cudaStreamSynchronize(str);
        printf ("%9.6f\n", (int) (dataSize * sizeof (int)), (t2 - t1) / iter);
    }
    cudaStreamDestroy (str);
    cudaFreeHost (h_data);
    cudaFree (d_data);
    cudaDeviceReset ();
}
```

The myCallBack() function of lines 5–10 uses a pointer to float to return the time instance it is called. Two different pointers are specified as callback parameters on lines 27 and 34, allowing us to measure and output a time difference on line 36. Admittedly, the use of the clock() function on line 8 limits the accuracy of