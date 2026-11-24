In this code, the variable _Any matches any message/pattern in the mailbox, so the recursive calls of flush_mailbox continue until there are no more messages in the box. At this point, the after clause immediately times out the receive form, so that the process does not suspend forever.

Erlang also includes an array of resources for developing distributed applications that run on a network of independent computers. Independent processes are embedded in software objects called nodes, which allow messages to be sent and received across a network of machines. The reader is encouraged to consult the Armstrong text [2007] for further information.

# Exercises

+   13.1 How many links does a fully linked distributed system with n processors need? How do you think this affects the design of fully linked systems with many processors?
+   
+   13.2 Some parallel processors limit the number of processes that a user can create in a program to one less than the number of processors available. Why do you think this restriction is made? Is such a restriction more or less likely on a SIMD or MIMD system? Might there be a reason to create more processes than processors? Explain.
+   
+   13.3 Is it possible to compute the sum of n integers in fewer than n steps. Describe how you could use k processors to do this, where k < n. Would there be any advantage to having k > n?
+   
+   13.4 The text mentioned that matrix multiplication can be done in n steps using n2 processors. Can it be done in fewer steps using more processors?
+   
+   13.5 Describe the difference between SPMD and MPMD programming. Would you characterize the program of Figure 13.3 as SPMD or MPMD? Why?
+   
+   13.6 In the chapter discussion, why did we use the term “MPMD” instead of “fork-join”?
+   
+   13.7 Explain why both large-grained and small-grained parallelism can be less efficient than medium grained. Give programming examples to support your argument.
+   
+   13.8 The C code of Figure 13.4 assumes that NUMPROCS is less than SIZE. What happens if NUMPROCS > SIZE? Rewrite the code of Figure 13.4 to take advantage of the extra processors if NUMPROCS > SIZE.
+   
+   13.9 Explain what happens in each step of the following UNIX pipeline:
+   ```
+   cat *.java | tr -sc A-Za-z '\n012*' | sort | uniq -c | sort -rn
+   ```
+   
+   13.10 Command-line windows in versions of Microsoft Windows also allow certain commands to be piped, such as `dir | more`. Determine if these pipes are true pipes in the UNIX sense (that is, each program in the pipe is a separate process, with no intermediate files saved to disk).
+   
+   13.11 A typical process synchronization problem is that of resource allocation. For example, if a system has three printers, then at most three processes can be scheduled to print simultaneously. Write a program to allocate three printers to processes in
+   (a) Java
+   (b) Ada95
+   (c) Ada83