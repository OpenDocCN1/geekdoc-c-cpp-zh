```
//********************************************************************************
// Host front-end function that allocates the memory and launches ->
// the GPU kernel
double hostFE (double upperY, double upperY, double lowerX, double ->
    lowerY, int imgA, int imgB, int resX, int resY)
{
    auto t1 = high_resolution_clock::now ();
}
cl_int errNum;
cl_device_id devID;
cl_event kernComplete;
// context and queue setup
setupDevice (cont, q, NULL, devID);
//
// read program source and build it
if (!setupProgramAndKernel (devID, cont, "kernel.cl", pr, ->
    mandelKernel", kern))
{
    if (pr != 0)
    printf ("Error: %s\n", getCompilationError (pr, devID));
    cleanup ();
    return 1;
}
// check if SVM is supported
char attr[20];
size_t attrlen;
clGetDeviceInfo (devID, CL_DEVICE_VERSION, 20, (void *) attr, &->
    attrlen);
if (attr[7] == '1') // Character at position 7 is the ->
    OpenCL major version
    OCL2Support = false;
if (OCL2Support)
data = (unsigned char *) clSVMAlloc (cont, CL_MEM_READ_WRITE, ->
    resX * resY * sizeof (unsigned char), 0);
else
d_data = clCreateBuffer (cont, CL_MEM_READ_WRITE, resX * resY ->
    * sizeof (unsigned char), NULL, &errNum);
data = new unsigned char[resX * resY];
}
double stepX = (upperX - lowerX) / resX;
double stepY = (upperY - lowerY) / resY;
if (OCL2Support)
errNum = clSetKernelArgSVMPointer (kern, 0, data);
else
```