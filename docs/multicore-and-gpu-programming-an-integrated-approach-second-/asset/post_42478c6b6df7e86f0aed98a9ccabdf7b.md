
to the 4.0 additions where relevant, although in the absence of a proper implementation release, running examples are impossible. Many Linux distributions (Ubuntu being one of them) offer installation packages for OpenMPI and MPICH. Installation in Ubuntu Linux can be as simple as:

Listing 5.1: Installing OpenMPI in Ubuntu.

```
$ sudo apt install openmpi*
```

Differences between the libraries lay not only in the degree of compliance to the standard, but also in the level of optimization, the architectures supported (custom or otherwise, like, e.g., support of Infiniband), and the tools used for program development, deployment, management, and instrumentation.

MPI uses a language-independent specification to describe the semantics of the supported calls. These are made available to programmers via specific language bindings or APIs. MPI-1 implementations typically offered bindings for C and Fortran. Later C++ bindings also became available, but they were completely removed from the standard later. In the sections that follow we offer examples that use the C bindings as provided by the MPI library and the C++ bindings as implemented by the Boost.MPI wrapper library wherever possible. The Boost set of libraries is considered the breeding ground for libraries that could later become part of the C++ Standard Library. The Boost.MPI library offers a welcome level of abstraction in comparison to the C bindings.1

While it is possible to learn to use MPI only via the Boost.MPI classes, study of the C bindings reveals certain aspects of the MPI operations that are critical for a thorough understanding of the standard. It is therefore recommended that the reader does not skip over the C-only sections of the text. Additionally, Boost.MPI currently covers only a subset of the full MPI standard.

MPI remains relevant even today in the era of multiple cores, due to its flexible design. The primary concern of a software engineer is to decompose the target application into parts that can be executed as separate processes. The MPI runtime environment will take care of the actual mapping (guided or otherwise) of processes to physical nodes/CPUs. The underlying machine can be easily switched between a multicore PC and an intranet of homogeneous or even heterogeneous machines.

It is indicative of the importance of MPI that Nvidia's CUDA toolkit supports (since version 4.1) MPI communication primitives involving GPU memory. This opens up a whole new world of possibilities for GPU programming, as we explore in Chapter 6.

1 Boost.MPI offers a different set of C++ bindings than the ones originally introduced in the MPI standard. The latter are considered deprecated as of MPI-2.2 and they have been completely removed from MPI-3.0. The rationale is that they barely offer anything different from their C counterparts.

## 5.3 Core concepts

The abstraction MPI presents is one of processes that can exchange messages with each other, just by specifying the other end of the communication operation. The processes could just as easily deployed over a single machine or a network of heterogeneous machines without needing to modify or recompile the code. A configuration file and/or command-line parameters allow the control of the deployment at launch-time. The MPI library and runtime environment are responsible for:

- **Process identification**: A unique non-negative number per process, also known as a _rank_ in MPI nomenclature, is used for this purpose. This identification number is defined within the context of a group of processes, known as a communicator. By default, all processes in an MPI program belong to the global communicator identified by the symbolic constant `MPI_COMM_WORLD`. In the following sections we also use the term node to refer to an MPI process.
- **Message routing**: MPI takes care of efficiently delivering the messages to their destinations by using either sockets (for intramachine communications) or shared buffers (for intramachine communications).
- **Message buffering**: Once a message has been dispatched by its sender, it is typically buffered by MPI on its way to its destination. Multiple messages can await collection in a receiver's MPI buffer space. MPI provides mechanisms for delegating buffering duties to the application. This can be useful for managing very big messages.
- **Data marshaling**: MPI accommodates the construction of parallel machines from heterogeneous architectures (e.g., big-endian and small-endian) by converting data representations to suit the message's destination. This is the reason why MPI calls require the explicit declaration of the data types being communicated.

In the following sections we use the C-language bindings exclusively to present and explain the different functions offered by MPI. Fortran bindings are almost identical with the C ones (the naming is different in the sense that all function names are upper-case). C++ bindings have been completely removed from the standard since MPI 3.0. C++ users can either use the C bindings or resort to the excellent Boost.MPI library which is presented in Section 5.22.

## 5.4 Your first MPI program

The typical structure of a C MPI program is shown below:

Listing 5.2: Skeleton of a C MPI program.

```c
#include <mpi.h>

int main(int argc, char **argv)
{
    ...
}

// No MPI calls prior to this point
MPI_Init(&argc, &argv);

// MPI statements

MPI_Finalize();
// No MPI calls beyond this point
... }
```

The MPI_Init function initializes the MPI execution environment by, for example, allocating the memory space necessary for message buffering. Command-line parameters are also parsed in order to extract any directives to MPI, hence the parameter list of MPI_Init. MPI_Finalize terminates the MPI execution environment and frees up any resources taken up by MPI.

The naming convention used by MPI for C is that functions start with the MPI_ prefix and only the first letter of the remaining function name is capital. If the name is made of multiple components, they are separated by an underscore, e.g., MPI_Comm_size. Constants follow the same rule, with the exception that all characters are upper-case.

Along the lines of the traditional "Hello World" programs, the "mpihello.c" program in Listing 5.3 prints a greeting from every MPI process spawned.

Listing 5.3: MPI's "Hello World" in C.

```c
#include <mpi.h>
#include <stdio.h>
int main (int argc, char **argv)
{
    int rank, num;
    MPI_Init (&argc, &argv);
    MPI_Comm_rank (MPI_COMM_WORLD, &rank);
    MPI_Comm_size (MPI_COMM_WORLD, &num);
    printf ("Hello from process %i of %i\n", rank, num);
    MPI_Finalize ();
    return 0;
}
```

Line 7 in Listing 5.3 is where each MPI process requests to find out its ID/rank in the global communicator MPI_COMM_WORLD. The communicator's size, i.e., the total number of processes, is determined on line 8. Processes are numbered from 0 to N − 1, where N is the communicator size. To compile the above program, the mpicc command can be used to automate the process²:

2 Please note that all the examples of this chapter, the files (source code, binary, or otherwise) are assumed to be in the current directory and the current directory is in the $PATH environmental variable. If this is not the case, a relative or an absolute pathname has to be used.

![](img/3bb2d26f75394d1c5a3c31f11b290faf_257_0.png)

FIGURE 5.1 Intranet example used for explaining MPI execution configurations.

```
$ mpicc mpihello.c -o mpihello
```

where the `-o` flag determines the filename of the executable generated.

The same can be accomplished by calling the GNU C compiler (`gcc`) directly:

```
$ gcc hello.c -o hello2 -I /usr/include/mpi -lmpi
```

The benefit of using `mpicc` is that we avoid the hassle of having to specify where the header files are located (with the `-I` switch) and which libraries to link with (the `-lmpi` switch).

The execution environment is determined during program launch via the `mpirun` command.3 In order to explore both intra- (i.e., single) and internode (i.e., over multiple machines) deployment, we will assume that we have at our disposal the heterogeneous network shown in Fig. 5.1. Assuming that the user is running the program from a console window in the `hermes` laptop, spawning a group of four processes is as simple as entering:

```
$ mpirun -np 4 mpihello
```

This will in turn produce an output which may or may not resemble the ones shown in Table 5.1, as there is no guarantee on the relative timing of the different processes. The third column in Table 5.1 clearly reveals the problems that uncoordinated console output can cause in this case. The solution to this problem would be to designate only one of the processes to output to the console (for more see Section 5.18).
