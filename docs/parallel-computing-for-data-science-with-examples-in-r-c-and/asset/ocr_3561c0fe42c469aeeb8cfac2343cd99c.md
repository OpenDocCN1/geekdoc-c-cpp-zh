```
hm = (int *) malloc(msize);
// as a test , fill matrix with consec. integers
int t = 0,i,j;
for (i = 0; i < n; i++) {
    for (j = 0; j < n; j++) {
        hm[i*n+j] = t++;
    }
}
// allocate matrix space at device
cudaMalloc((void **)&dm,msize);
// copy host matrix to device matrix
cudaMemcpy(dm,hm,msize,cudaMemcpyHostToDevice);
// allocate host , device rowsum arrays
int rssize = n * sizeof(int);
hrs = (int *) malloc(rssize);
cudaMalloc((void **)&drs,rssize);
// set up threads structure parameters
dim3 dimGrid(1,1); // n blocks in the grid
dim3 dimBlock(1,1,1); // 1 thread per block
// launch the kernel
find1elt<<<dimGrid,dimBlock>>>(dm,drs,n);
// wait until kernel finishes
cudaThreadSynchronize();
// copy row vector from device to host
cudaMemcpy(hrs,drs,rssize,cudaMemcpyDeviceToHost);
// check results
if (n < 10)
for(int i=0; i<n; i++) printf("%d\n",hrs[i]);
// clean up, very important
free(hm);
cudaFree(dm);
free(hrs);
cudaFree(drs);
}
```

Here is the overview:

+   • One needs to bring in the CUDA defines:
+   
+   #include <cuda.h>
+   
+   • The main() function runs on the CPU, as usual.