```
382 AUE_MAC_GBTF_FILE ALL { int __mac_getfile( char *path_p,
383 AUE_MAC_SBTF_FILE ALL { int mac_set_mac( char *path_p,
384 AUE_MAC_GBTF_LINK ALL { int mac_get_link(char *path_p,
385 AUE_MAC_SBTF_LINK ALL { int mac_set_link(char *path_p,
386 AUE_MAC_GBTF_PROC ALL { int mac_get_proc(struct mac *mac_p); }
387 AUE_MAC_SBTF_PROC ALL { int mac_set_proc(struct mac *mac_p); }
388 AUE_MAC_GBTF_FD ALL { int mac_get_fd(int fd, struct mac *mac_p); }
389 AUE_MAC_SBTF_FD ALL { int mac_set_fd(int fd, struct mac *mac_p); }
390 AUE_MAC_GBTF_PID ALL { int mac_get_pid(pid_t pid,
    struct mac *mac_p); }
391 AUE_MAC_GBTF_LCID ALL { int mac_get_lcid(pid_t lcid,
    struct mac *mac_p); }
392 AUE_MAC_GBTF_LCTX ALL { int mac_get_lctx(struct mac *mac_p); }
393 AUE_MAC_SBTF_LCTX ALL { int mac_set_lctx(struct mac *mac_p); }
```

In this example, you're interested in how mac_syscall is handled; this is the syscall all of the user space functions discussed earlier in libsandbox ended up calling. This call is provided for policy extensions to dynamically add syscalls of their own. The first parameter is used to select the policy extension by mpc_name (for the Sandbox, this will always be the NUL terminated string "Sandbox"). The second parameter is used to select which subsystem is called in the policy. The last argument is a void * representing any arguments passed to the policy subsystem.

After looking up the policy by name, TrustedBSD calls the mpo_policy_syscall function defined by that policy. In our firmware, the mpo_policy_syscall function pointer for the "Sandbox" policy points to sub_805F70B4. This function handles all configuration of the sandbox for a given process. This function is where any audit of the syscall handling and parsing should begin; most untrusted user space data is copied into the kernel here.

At this point, the two sides, kernel and user, have met. You can follow a call to sandbox_init from the example programs through libsandbox to the mac_syscall trap into TrustedBSD and finally meet the sandbox kernel extension. At this point, you've accumulated enough knowledge of the system to audit the path of untrusted data from user space if you're looking for a kernel bug. On the other hand, this is not the place to begin looking for a sandbox escape. The next section addresses this goal by examining the path a normal system call takes through the sandbox and discussing how the operation is evaluated against the process's profile.