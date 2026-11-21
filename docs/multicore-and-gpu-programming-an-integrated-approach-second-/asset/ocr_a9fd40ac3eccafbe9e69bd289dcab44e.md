![](bbox=[0.223, 0.122, 0.843, 0.368])

FIGURE 6.27 Partial view of the CUDA plugin options in the Eclipse Preferences dialog.

Most users would find themselves in the second scenario, i.e., using a remote machine (e.g., a shared server) for debugging purposes.

Currently this limitation has been removed for devices of compute capability 3.5 and above by allowing the debugger to remove the GPU for display purposes when a breakpoint in kernel code is reached. This functionality had to be explicitly enabled by one of the following command shell actions in CUDA 10:

```
$ set cuda software_preemption on
# OR
$ export CUDA_DEBUGGER_SOFTWARE_PREEMPTION=1
```

Starting with CUDA 11, this is an option that should be enabled within the Eclipse IDE as shown in Fig. 6.27 for devices below compute capability 6.0.

In this section we will explore how Nsight Eclipse Plugins Edition can be used for remote debugging, following one of the most probable scenarios that one can encounter in HPC or cluster environments.

A remote debugging session can be initiated by selecting to use the remote Nvidia CUDA GDB as shown in Fig. 6.28.

The next dialog, which is shown in Fig. 6.29, controls how the remote system will get the application. Unless a common filesystem, e.g., an NFS volume, is used, this has to be done by uploading the compiled binary. If the remote system is used for the very first time, pressing “Manage” allows the user to specify the connection details.

The connection details, including the DNS name or IP address of the remote machine, the connection protocol and port, the user credentials, and the paths of the needed executables (cuda-gdbserver) and libraries, can be supplied with the sequence of dialogs shown in Fig. 6.30.

Typically, the defaults on the dialogs should serve well the majority of the users.