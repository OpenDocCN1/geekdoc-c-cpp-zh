![](bbox=[0.28, 0.11, 0.72, 0.38])

**FIGURE 6.41** Intranet example used for explaining the MPMD deployment of an MPI program that utilizes GPU-equipped, multicore nodes.

```
--host perseas -np 1 aesMPI in512.dat ciphertext.dat 16777216 512
--oversubscribe --host perseas -np 7 aesMPICPUWorker in512.dat <-
ciphertext.dat 16777216 512
```

The “oversubscribe” switch prevents the MPI runtime from complaining about trying to use an already occupied node. The above lines need to be stored in an application file (e.g., “encryptionMPMD.conf”) and used in the following fashion:26

```
$ mpirun --app encryptionMPMD.conf
```

MPI numbers the spawned processes in the order they are listed in the appfile. So, the appfile in Listing 6.59 processes the processes shown in Table 6.9. The quad-core achilles machine is scheduled to run five MPI processes, as the master process is mostly idle in terms of CPU time, dedicated to exchanging messages with the workers.

# ## 6.15.2.4 Performance comparison

Compared to the previous case study, AES encryption has the additional characteristic of putting a big emphasis on I/O. In this section we explore not only the issue of GPU code optimization, but also the issue of overall efficiency, especially in comparison with a CPU implementation. In order to produce a quantitative answer to this question, the code presented in the previous sections is structured so that file I/O is