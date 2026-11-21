```
size_t idxSpace[] = { (size_t) inImg.x_dim, (size_t) inImg.y_dim };
size_t localWorkSize[] = { 16, 16 };
// enqueue kernel execution request
errNum = clSetKernelArg(kernel, 0, sizeof(cl_mem), (void *) &
d_inImg);
errNum |= clSetKernelArg(kernel, 1, sizeof(int), (void *) &
errNum |= clSetKernelArg(kernel, 2, sizeof(int), (void *) &
errNum |= clSetKernelArg(kernel, 3, sizeof(cl_mem), (void *) &
errNum |= clSetKernelArg(kernel, 4, sizeof(int), (void *) &
errNum |= clSetKernelArg(kernel, 5, sizeof(cl_mem), (void *) &
errNum |= clSetKernelArg(kernel, 6, sizeof(cl_sampler), (void *) &
if (isError(errNum, "Failed to set kernel parameters"))
{
    cleanup();
    return 1;
}
errNum = clEnqueueNDRangeKernel(q, kernel, 2, NULL, idxSpace, 
    localWorkSize, 0, NULL, &kernComplete);
if (isError(errNum, "Failed to launch kernel"))
{
    cleanup();
    return 1;
}
// collect the results by copying them from the device to the host memory
size_t origin[] = { 0, 0, 0 };
size_t region[] = { (size_t) inImg.x_dim, (size_t) inImg.y_dim, 1 };
cl_event waitList[] = { kernComplete };
clEnqueueReadImage(q, d_outImg, CL_TRUE, origin, region, 0, 0, 
inImg.pixels, 1, waitList, NULL);
inImg.write(avg[2]);
// release resources
cleanup();
return 0;
```