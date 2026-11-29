arguments to pass to the target; since sayHi takes no arguments, args is an empty tuple in this example. Note the inclusion of comments for the assistance of the student in this constructor call.

Finally, the child process is started with the start method. At this point, both the parent process and the child process want to run. On a multicore system, they can run in parallel; on a single-core system, they will run concurrently.

Immediately in this example we can see the idea of parallelism as a medium for traditional course topics. Ideally, at this point students will have had some experience with using classes, constructors, other methods, and instance variables. And yet they might not yet be fully comfortable with these ideas, and/or may not see their value. This early example gives students additional practice with these concepts. Through the Process class, a very significant amount of functionality is gained for very little programming effort. The Process class interacts with the operating system to create a new process registered with the scheduler, ready to access shared processor resources. This is an excellent illustration of the power of encapsulation and object-oriented programming.

# Sample key ideas

+   • To create a child process, call the Process constructor, specifying a target (the function to be run—without parentheses), and also specifying the arguments that will go to that target function.
+   • The Process class has many instance variables, including pid and name, which are public and can be used to identify the process. current_process().pid gives the pid of the currently running process (same name for name).
+   • current_process() is a function defined in the multiprocessing module. It is an expression, giving a Process object representing the currently running process.
+   • The Process class has a start method that must be called for the process to start doing its task.

# 3.6.2 SPAWNING MULTIPLE PROCESSES

Immediately after the example above, a short active exercise is helpful:

Copy the “Spawning a single process” example in Figure 3.1, and modify it to create three processes, each of which says “Hi” as above.

A solution is provided in Figure 3.2. It is important to point out to students that each process uses the same sayHi function defined above, but each process executes that function independently of the others.

While this exercise is just a trivial extension of the previous example, we find it helpful to give the students hands-on experience with the multiprocessing module as soon as possible. This short exercise can give the students an early successful experience.