```
// actual size of "param" (IN/OUT)
// Ignored if set to NULL.
```

The parameter name required for the compilation log is CL_PROGRAM_BUILD_LOG.
The size of the error description string is unknown, so there are two alternatives:
(a) allocate a buffer big enough for any error or (b) run a sequence of two calls,
one for getting the error string size and one for getting the actual string. The latter
approach is shown below:

```
size_t logSize;
// Retrieve message size in "logSize"
clGetProgramBuildInfo(program, deviceID, CL_PROGRAM_BUILD_LOG, 0, ←
NULL, &logSize);

// Allocate the necessary buffer space
char *logMsg = (char *)malloc(logSize);

// Retrieve the actual error message
clGetProgramBuildInfo(program, deviceID, CL_PROGRAM_BUILD_LOG, ←
logSize, logMsg, NULL);
printf(("Error : %s\n", logMsg);
```

In Section 7.4.1 we show how this aspect of the development process can be simplified.

# 7.4.1 Summarizing the structure of an OpenCL program

At this point we can summarize the skeleton of an OpenCL program sans the error
checking logic, as illustrated in Listing 7.3.

Listing 7.3: An OpenCL C skeleton program.

```
// File : skeleton.cpp

//...
#include <CL/cl.h>

string kernSource = ""; // static OpenCL source, or it can be read ←
from a file

//==============================================================

void cleanup (cl_context c, cl_command_queue q, cl_program p, ←
cl_kernel k)
{
if (k != 0) clReleaseKernel (k);
if (p != 0) clReleaseProgram (p);
if (q != 0) clReleaseCommandQueue (q);
if (c != 0) clReleaseContext (c);
// add other device resources that need to be released
```