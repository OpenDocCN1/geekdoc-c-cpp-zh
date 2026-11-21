+   5. If you want, you can indent the statements within the `lock()` block to improve the appearance of the code. This step is not necessary to produce a functioning program.

+   6. Save the file, then compile and execute it. Figure 15-23 shows a typical execution. Each withdrawal and new balance makes sense because only one account owner can make a withdrawal at a time. From the moment one thread accesses the previous balance, until the moment the withdrawal process is complete, no other threads can interfere. When the balance reaches 0, no more withdrawals are allowed.

![](bbox=[0.66, 0.1, 0.97, 0.49])

Figure 15-23 Typical execution of the BankAccount2 program

# CHAPTER SUMMARY

+   » A thread is the flow of execution of one set of program statements. C# allows you to launch, or start, multiple threads that execute concurrently, whether you use a single-processor or multiprocessor machine. Using multiple threads of execution is known as multithreading. The concept of sharing processor time is known as time-slicing. Multithreaded programs often run faster, but more importantly, they are more user friendly.

+   » A Thread object can be in one of several states during its life, including Unstarted, Running, and Stopped. A program that instantiates a Thread object passes a ThreadStart delegate to the object's constructor; the delegate is initialized with a parameterless void method.

+   » Threads have a number of useful properties that provide information about them. A thread can reside in the Background state at the same time it resides in any of the other states; you can place a thread in the Background state by setting its IsBackground property to true. A process must wait for all foreground threads to finish executing and enter the Stopped state before the process can end.

+   » You can create a wrapper class to facilitate working with the limitation of parameterless delegate methods used by Threads.