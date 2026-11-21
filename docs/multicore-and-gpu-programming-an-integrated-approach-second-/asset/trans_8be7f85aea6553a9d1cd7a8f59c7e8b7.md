

For example, the following code:

```
// File : linear_clause2.cpp
int i, j, l;
#pragma omp simd linear(i) linear(j:2)
for (int k = 0; k < 4; k++)
    printf("SIMD %i %i %i\n", k, i, j);
printf("POST LOOP %i %i\n", i, j);

#pragma omp parallel for linear(i) linear(j:2)
for (int k = 0; k < 4; k++)
    printf("FOR %i %i %i\n", k, i, j);
printf("POST LOOP %i %i\n", i, j);
```

produces this output:

```
SIMD 0 1 1
SIMD 1 1 1
SIMD 2 1 1
SIMD 3 1 1
POST LOOP 4 1 1
FOR 1 2 3
FOR 0 1 1
FOR 3 4 7
FOR 2 3 5
POST LOOP 4 7
```

Noteworthy observations are that the simd loop output is in order, while the parallel for loop is not. Also, the i and j variables are modified during the second loop and they keep the value of the last iteration after the loop exits.

If we would like the simd loop to exhibit the same exit behavior, then we should have:

```
#pragma omp for simd linear(i) linear(j:2)
for (int k = 0; k < 4; k++)
{
    printf("SIMD %i %i %i\n", k, i, j);
    i++;
    j+=2;
}
i = -2; // adjust values after the loop
j = 2;
```

## 8.9 将工作卸载到设备

Since the 4.0 incarnation of the standard, OpenMP supports the migration of workload (so-called offloading) to accelerators such as GPUs or many-core computing devices (such as Intel's Phi).

![](img/3bb2d26f75394d1c5a3c31f11b290faf_770_0.png)

### 图 8.10 OpenMP 加速器支持的系统模型

OpenMP models a heterogeneous platform as consisting of a host (the CPU with one or more cores) and one or more devices (e.g., GPUs), called targets, as shown in Fig. 8.10.

A structured block can be offloaded to any of the attached devices, by selecting the “target” of the offloading action. The devices can be queried and selected with the following functions:

```
// Returns the number of available devices
int omp_get_num_devices();

// Returns the number that corresponds to the default device
int omp_get_default_device();

// Sets the default device to be the one identified by “dev_num”
void omp_set_default_device(int dev_num);

// Returns the device number the executing thread is running on
int omp_get_device_num();

// Returns a number identifying the host “device”
int omp_get_initial_device();
```

In addition, OpenMP supports a device clause for selecting the target device in the directives that are covered in subsequent paragraphs.

Alternatively, one can define the OMP_DEFAULT_DEVICE environment variable for setting which device to be selected by default. For example:

```
$ export OMP_DEFAULT_DEVICE=0 # Works in BASH
```

Each computing device in a heterogeneous platform is associated with a data environment that holds the variables residing in its memory space. A variable may exist in multiple data environments, and keeping the copies consistent and up-to-date is one of OpenMP’s mandates. The data environments may be distinct (as is the case for discrete GPUs), they may share physical memory (as is the case of APUs), or they may have some automated sharing mechanism like unified memory (available in OpenMP 5.0).

The directives that OpenMP incorporates for device operations support fall into two categories: work-sharing constructs and data management constructs, as explained in the following sections.

### 8.9.1 设备工作共享指令

The new set of directives are used in tandem with the ones covered so far in this chapter. The first one is the target directive:

```
#pragma omp target
structured_block
```

which migrates the structured block that follows and the *data required to run it* to a device. A new task is created for running the associated structured block by a single thread.

By default, the scalar data and pointers referenced in the structured block are treated as `firstprivate` (see Section 8.3.5), and the arrays are copied *to* the device before the start of the execution and *from* the device after the execution is complete. In the next section we examine how this behavior can be modified/fine-tuned.

Obviously a single thread executing the structured block would translate to a slowdown and not a speedup! A single thread cannot take advantage of the multiple streaming multiprocessors (SMs) in a CUDA device or the multiple compute units (CUs) in an OpenCL one. The solution is the introduction of another directive:

```
#pragma omp teams
structured_block
```

The `teams` directive creates a league/collection of teams/groups of threads. One thread from each team is initially assigned to run the associated structured block. The `teams` is equivalent to the `parallel` directive in the sense that all the initial threads execute the same block.

Each team of threads corresponds to a CUDA block or an OpenCL work group. So the league of teams corresponds to a CUDA grid or an OpenCL index space. All the threads that are initiated by `teams` and its nested directives are called the **contention group**. The official OpenMP definition for the term is “an initial thread and all its descendants.”

The size of the league and the size of the individual teams can be controlled with appropriate clauses:

- num_teams ( lower-bound : upper-bound ); If the optional lower-bound is missing, a fixed number of teams are created, equal to the upper-bound. Otherwise, the actual number of teams is implementation-specific and within the supplied boundary.
- thread_limit ( integer-expression ); Upper limit for the total number of threads in all the teams (not each team individually).

In general, explicit management of the `num_teams` and `thread_limit` clauses creates code that is not platform-agnostic and that will have a hard time delivering decent results on every deployment platform. For this reason, and unless algorithm design concerns impose otherwise, it is advisable to let the OpenMP runtime figure out the best number of teams and their threads.

A thread can recover the number of the team it belongs to by using the `omp_get_team_num()` function. Following OpenMP conventions, the `omp_get_num_teams()` – if called within a `teams` construct – returns the number of teams created.

There are still two major hurdles to overcome in order to fully utilize a GPU: (a) each team of threads process a different part of the workload and (b) have all the threads in a team (and not just the initial one) participate in the computation.

The first problem can be overcome by using the `omp_get_team_num()` and `omp_get_thread_num()` functions to identify the location of a thread in the contention group and diverge execution accordingly. The `omp_get_thread_num()` function returns the ID of the thread within a team, i.e., something similar to the `get_local_id()` function in OpenCL and the `threadIdx` intrinsic variable in CUDA.

A better solution is using the `distribute` directive, which must be nested inside a `teams` directive and must be immediately followed by a `for` loop. Any code that is between the teams and `distribute` directives will be executed by all the initial teams threads. Consider the following code snippet:

### Listing 8.32: Device matrix multiplication code that utilizes the target, teams, and distribute directives.

```
// File : teamsEx.cpp
int a[k][n], b[n][k], c[n][n];

#pragma omp target
#pragma omp teams
{
#pragma omp distribute
for(int i=0;i<k;i++)
#pragma omp parallel for
for(int j=0;j<n;j++)
for(int k=0;k<n;k++)
c[i][j]+= a[i][k]*b[k][j];
}
```

The result of each of the directives is shown in Fig. 8.11.

Lines 4–9 in Listing 8.32 can be also combined into one directive:

```
#pragma omp target teams distribute parallel for collapse (2)
for(int i=0;i<k;i++)
for(int j=0;j<n;j++)
for(int k=0;k<n;k++)
c[i][j]+= a[i][k]*b[k][j];
```

As has been extensively discussed in Chapters 6 and 7, GPUs come into their own only if the workload is sufficiently large to justify the deployment overhead.

A structured block can be conditionally offloaded to a GPU by using the `if` clause:

![](img/3bb2d26f75394d1c5a3c31f11b290faf_773_0.png)

### FIGURE 8.11 Generation of threads by the matrix multiplication code in Listing 8.32.

The target directive can be also combined with a depend clause (see Section 8.5.2) so that it can synchronize with other tasks and a nowait clause that creates a new host task to launch the device code asynchronously. An alternative to using the nowait clause is to explicitly create a task “wrap” around the target construct.

The program in Listing 8.32 can be compiled with the following commands, using either the GNU or the Clang C++ compilers:

```
$ g++ -fopenmp -ffload-nvptx-none -fno-stack-protector -ffload=-lm teamsEx.cpp -o teamsEx
# OR
$ clang++-9 -fopenmp -fopenmp-targets=nvptx64 teamsEx.cpp -o teamsEx
```

The notable additions to the GNU compiler switches are -foffload=nvptx-none, which specifies the offload target device (in our case Nvidia PTX), and -fno-stack-protector, which treats a possible compilation error encountered during the invocation of the cross-compiler (the compiler targeting the device). If your compiler does not have this issue, it can be safely omitted.

By changing the value fed to the -foffload switch, we can target AMD GPUs (with “hsa”) or Intel’s Phi processors (with “x86_64-intelmicelim-linux-gnu”). On the side of the Clang compiler, the produced executable will default to the GPU architecture specified during the compilation of the Clang tools. One can override this default by adding an explicit switch such as “-xopenmp-target -march=sm_70” (see the meaning of the sm_* symbolic names in Section 6.4).

The extra offload switch for the GNU compiler (i.e., “-ffload=-lm”), although not required for the particular example, ensures that any math functions that are supposed to run on the device are properly linked and called by the device code.

