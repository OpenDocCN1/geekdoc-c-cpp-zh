```
errNum |= clSetKernelArg (countKernel, 4, sizeof (int), (void *) &
end);
errNum |= clSetKernelArg (countKernel, 5, 256 * sizeof (int), NULL
);
if (isError (errNum, "Failed to set kernel parameters for
freqCount"))
{
cleanup ();
return 1;
}
errNum = clSetKernelArg (reduceKernel, 0, sizeof (cl_mem), (void *)
& countPipe);
errNum |= clSetKernelArg (reduceKernel, 1, sizeof (cl_mem), (void *)
& mode);
errNum |= clSetKernelArg (reduceKernel, 2, sizeof (int), (void *) &
k);
errNum |= clSetKernelArg (reduceKernel, 3, sizeof (int), (void *) &
kst);
errNum |= clSetKernelArg (reduceKernel, 4, sizeof (int), (void *) &
errNum);
errNum |= clSetKernelArg (reduceKernel, 5, 256 * sizeof (int),
NULL);
if (isError (errNum, "Failed to set kernel parameters for modeFind
"))
{
cleanup ();
return 1;
}
errNum = clEnqueueNDRangeKernel (q, countKernel, 1, NULL,
idxSpace_k1, localWorkSize_k1, 0, NULL, NULL);
if (isError (errNum, "Failed to launch freqCount"))
{
cleanup ();
return 1;
}
errNum = clEnqueueNDRangeKernel (q, reduceKernel, 1, NULL,
idxSpace_k2, localWorkSize_k2, 0, NULL, NULL);
if (isError (errNum, "Failed to launch modeFind"))
{
cleanup ();
return 1;
}
// collect the results by copying them from the device to the host
// memory
int h_res [2];
errNum = clEnqueueReadBuffer (q, d_mode, CL_TRUE, 0, 2 * sizeof (
int), h_res, 0, NULL, NULL);
```