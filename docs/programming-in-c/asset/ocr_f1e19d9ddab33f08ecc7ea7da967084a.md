# SUMMARY

Multithreaded programming is one of the significant improvements in the C11 standard. The interest in multithreaded programming is growing rapidly due to the proliferation of multicore processors. In addition to PCs, the smart phones and tablets use multicore processors now. The dual core systems are more common now although quad core is becoming popular. In multi-core processors the multiple processors can be assigned to carry out different parts of the program. When a program splits the tasks to separate threads a multi-core system can run these threads in parallel. In this Chapter we discussed about the role of operating system and kernel. We discussed about single user, multiuser, time sharing and multitasking operating systems. A thread is a piece of code which can run independently in the context of a process or program. A program can be visualized as a collection of threads. We discussed about how to create multiple threads. We also learned that threads are to be joined so as to avoid the execution terminating before a thread terminates. We introduced Sleep() function so as to give a fair chance to each thread in a program. We discussed about how to handle errors while creating and joining threads. Finally we discussed about synchronization of threads. This will protect important data by providing mutex locks.

# REVIEW QUESTIONS

+   1. Say true or false:
+   (a) Thread is nothing but a process.
+   (b) A process may consist of number of independent threads.
+   (c) pthread_create takes two arguments.
+   (d) POSIX thread is published as a standard.
+   (e) pthread is the name of the header file to be included in C programs implementing multiple threads.
+   (f) We have to specify –pthread while compiling thread programs.
+   (g) _a_lock used in the programs is a keyword.
+   (h) Use unlock mutex before the thread execution begins.
+   (i) There should be a corresponding unlock statement for every mutex lock statement.
+   (j) Mutex object allows access to the resource to many threads at a time.
+   (k) Semaphore object allows access to the resource to only one thread at a time.
+   (l) A signalled state does not allow access objects to access and modify data.
+   (m) A non-signalled state does not allow access objects to access and modify data.
+   2. Compute the expected result of the program and then verify correctness by executing the program.
+   (i)
+   ```c
+   //Example E19x7.c
+   #include<stdio.h>
+   #include<stdlib.h>
+   #include<unistd.h>
+   #include<time.h>
+   #include<pthread.h>
+   #include<Windows.h>
+   int main()
+   {
+   ```