Note: This chapter has no quiz.

# Objectives

In this chapter, you learn to

+   - identify the resources that are used by a SAS program
+   - identify the main factors to consider when you assess the efficiency needs at your site
+   - identify common efficiency trade-offs
+   - select the appropriate SAS system option(s) to track and report the resource usage statistics that you want in your operating environment
+   - interpret resource usage statistics that are displayed in the SAS log in the z/OS, UNIX, and Windows operating environments
+   - identify the guidelines that you should follow in order to benchmark effectively.

# Overview of Computing Resources

Running a SAS program requires the programmer and the computer to perform a variety of tasks. The *programmer* must determine the program specifications, write, submit, test, and maintain the program. The *computer* must load the required SAS software components and the program into memory, compile the program, locate the data that the program requires, execute the program, and store the SAS data set or output report.

The following resources are used to run a SAS program:

| Resource | Description |
|---|---|
| programmer time | the amount of time required for the programmer to write, test, and maintain the program. Programmer time is difficult to quantify, but it can be decreased through well-documented, logical programming practices and the use of reusable SAS code modules. |
| CPU time | the amount of time the central processing unit (CPU) uses to perform requested tasks such as calculations, reading and writing data, conditional logic, and iterative logic. |