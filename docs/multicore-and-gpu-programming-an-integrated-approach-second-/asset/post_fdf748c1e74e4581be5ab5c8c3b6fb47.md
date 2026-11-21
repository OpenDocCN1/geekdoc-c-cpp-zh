
```c
printf("Device %i is %s\n", i, devName);
}

cl_context_properties prop[] = {
    CL_CONTEXT_PLATFORM,
    (cl_context_properties) firstPlatformId,
    0    // termination
};

cont = clCreateContext (prop, numDev, devId,
    NULL,    // no callback function
    NULL,    // no data for callback
    &errNum);

if (isError(errNum, "Failed to create a context. "))
{
    exit(3);
}

q = clCreateCommandQueueWithProperties (cont, devID[0], qprop, &
    errNum);

if (isError(errNum, "Failed to create a command queue"))
{
    clReleaseContext (cont);
    exit(4);
}

// return chosen device ID
id = devID[0];
}
```

## F.6 Function setupProgramAndKernel

This function serves the runtime compilation of an OpenCL program, supplied in a file named by the programFile argument. A program object serves to encapsulate the details (line 19). The compilation of the program (line 24) targeting the device identified by the id parameter is not the end of the story, as a program can contain multiple kernel functions. Selecting the desired one (identified by the kernelName string) and packaging it as a cl_kernel object on line 28 is the final step.

It is noteworthy to mention the inclusion of line 23, so that OpenCL2.0-specific features, such as pipes, can be compiled properly.

This function is appropriate for simple device programs that have just a single kernel function.

### Listing F.6: OpenCL helper function setupProgramAndKernel.

```c
// Returns true if program was compiled successfully
bool setupProgramAndKernel(
    cl_device_id &id, // Reference to device to be
    // targeted (IN)
    cl_context cont, // Reference to context to be
    // utilized (IN)
    const char *programFile, // Pointer to file name
    // holding the source code (IN)
    cl_program &pr, // Returned program object
    // to be created (IN/OUT)
    const char *kernelName, // Pointer to string identifying
    // the kernel function (IN)
    cl_kernel &kernel) // Reference to kernel object
    // to be created (IN/OUT)
{
    cl_int errNum;
    char *source = readCLFromFile(programFile);

    pr = clCreateProgramWithSource (cont, 1, (const char**)&source, &NULL, &errNum);
    if(isError(errNum, "Failed to create program."))
        return false;

    char options[]="-cl-std=CL2.0";
    errNum = clBuildProgram (pr, 1, &id, options, NULL, NULL);
    if(isError(errNum, "Failed to build program."))
        return false;

    kernel = clCreateKernel (pr, kernelName, &errNum);
    if(isError(errNum, "Failed to create kernel."))
        return false;

    return true;
}
```

## G.1 DLTlib functions

The library does break good software engineering practices by making a number of data members public. The reason for this violation is just convenience, given the use of the library as a research tool primarily.

The mathematical underpinnings of the library have been published in [17] and [12]. These publications contain a far more extended analysis than the one allowed by a reference appendix.

The library provides methods for solving the partitioning and optimum node subset problems for three categories of problems:

- **Query processing**: Class of problems where the communication cost does not depend on the workload. Conceptually, it is similar to running a query on the records of a database. The overall execution time depends on the size of the tables, but the communication involves only a query statement and a result set.
- **Image processing**: Class of problems where the communication is linearly dependent on the size of the workload. Low-level image filtering is a characteristic example.
- **Image registration** (a.k.a. image query): A mix of the previous two cases where the distribution cost depends on the workload but the collection cost does not. Distribution cost entails the communication of the images against which a comparison is made, while the collection cost only accounts for the indices (and possibly comparison metrics) of the best matches.

The library is built around two classes: `Node` and `Network`. Tables G.1 and G.2 list the most significant data components of `Node` and `Network`, respectively. The notations used in these tables refer to the cost models of Section 11.3.1, i.e., Eqs. (11.5), (11.7), and (11.8), that we also list below for convenience:

```
$t_{comp}^{(i)} = p_l(part_i \cdot L + e)$,

$t_{distl}^{(i)} = l_l(a \cdot part_i \cdot L + b)$,

$t_{coll}^{(i)} = l_l(c \cdot part_i \cdot L + d)$.
```

Table G.1 Short reference of structure Node. Fields are listed in alphabetical order.

| Field | Type | Description |
|---|---|---|
| child | Node *[] | Array of pointers to children nodes. |
| collection_order | int | Used in the 1-port image query to encode the suggested collection order. |
| degree | int | The number of children of this Node. |
| e0 | double | The constant part of the computation. |
| L | double | The load assigned to tree rooted at this node. |
| Lint | long | The "quantized" load assigned to this node (not to subtree). |
| l2par | double | Link to parent, i.e., l<sub>k</sub>. |
| mi_part | double[] | Array of parts, one for each installment. |
| name | char[] | Identifier used for this node. |
| next_n | Node * | Pointer to the next Node structure in a linked list. |
| parent | Node * | Pointer to the parent Node. |
| part | double | The part of the computation assigned to a Node, in the case of one installment only. |
| power | double | Corresponds to p<sub>i</sub>. |
| through | char | A value of 1 indicates that the Node is not participating in the computation (e.g., too slow), instead sending all of its received load to its children. |

Table G.2 Short reference of data members of class Network.

| Field | Type | Description |
|---|---|---|
| head | Node * | Points to the first in a linked list of Node instances. Can be used to traverse the list and examine a solution. |
| valid | char | Set to 1 by the methods, to indicate if a solution to a partitioning problem is feasible and correct. It should be checked immediately after a partitioning is attempted. |
| clipping | char | Set by Quantify method to 1, if the set of current nodes has redundant items, i.e., a subset should be used. |

In the following subsections we summarize the most important methods offered by the Network class, categorized by the target partitioning problem they address.

### G.1.1 Class Network: generic methods

```c
// Removes Nodes with no assigned load from a Network
void ClipIdleNodes();
// Generates a random tree according to the given parameters
void GenerateRandomTree(
    bool ImageOrQuery, // 0: query, 1: image proc.
    int N, // number of nodes
    float min_p, // minimum p_i
    float max_p, // maximum p_i
    float min_l, // minimum l_i
    float max_l, // maximum l_i
    float min_e, // minimum e_i
    float max_e, // maximum e_i
    bool fulltree=false, // If true the internal nodes will be filled up with children up to the maximum degree specified by the MAX_NODE_DEGREE constant
    bool all_fe=false); // All nodes have a communication front-end?

// Inserts a Node in a Network and returns a reference to it
Node* InsertNode(char ec, // Name of node
    double speed, // p_i
    double e, // e_i
    char *parent, // Name of parent
    double link2parent, // l_i
    bool fe = false, // Comm. front-end equipped?
    bool thr = false); // Is it a "conductor" node? // i.e., does it participate in the computation?

// Overloaded version of the previous method. A reference to the parent Node is passed instead of its name
Node* InsertNode(char ec,
    double speed,
    double e,
    char *parent,
    double link2parent,
    bool fe = false,
    bool thr = false);

// Prints to standard output a description of the Node objects managed by a Network
void PrintNet(void);

// Prints the assigned parts to a Network's nodes
void PrintSolution(bool quantized = 0); // If set to true, the Lint field is used

// Rounds the assigned loads, to integer quantities. It returns the estimated execution time
double Quantify(bool ImageOrQuery, // 0: query. 1: image processing
    double ab, // contains the 'a' parameter
    // for image, or 'b' otherwise
    double cd); // contains the 'c' parameter
    // for image, or 'd' otherwise
```
