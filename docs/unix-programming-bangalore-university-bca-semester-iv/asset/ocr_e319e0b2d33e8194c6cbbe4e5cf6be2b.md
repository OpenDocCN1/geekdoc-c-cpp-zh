priority. The nice value of a process can range from 0 to 39, with 20 as the default nice value of a process. Thus, a process with a nice value 25 would execute slower than the one with a nice value 20.

To increase nice value of a process

Example 1: $ nice cat student.dat

This would increase the nice value of cat process from 20 to 30. The default value of 10 got incremented for the above command. If we desire, we can specify the value of the increment. As shown in Example 2.

Example 2: $ nice -15 cat student.dat

Now the cat process will have a nice value 35 (20 + 15). Note that the increment can range from 0 to 19. By incrementing the nice value we are putting cat process on a lower priority. The super user can reduce the nice value of a process as shown below.

Example 3: # nice -10 sort student.dat > output.dat

To list the various process running in memory with the nice value use the command ps with option –l i.e., $ ps –l.

# REVIEW QUESTIONS

# Conceptual Type

+   1. What is Application Software?
+   2. What is Unix system Architecture?
+   3. Write two external and internal commands.
+   4. Which is the process which cannot be killed using the kill command?
+   5. What is kernel?
+   6. hat is shell?
+   7. What is a pipe?
+   8. What are the modes in which a unix process can run?
+   9. What do you mean by unix utilities?
+   10. What do you mean by file naming conventions in UNIX.
+   11. What is the use of who command?
+   12. What is the use of mesg command?
+   13. Which is the process which can not be killed using the Kill command?