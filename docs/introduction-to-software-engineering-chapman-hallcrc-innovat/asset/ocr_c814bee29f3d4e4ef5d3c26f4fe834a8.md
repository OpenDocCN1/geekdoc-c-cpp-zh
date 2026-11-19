The Requirements Team then shows the Customer the well-known C program that is listed next. (This example was discussed previously in Chapter 1.) The Requirements Team and the Customer then discuss the size of this C program.

```
1. #include <stdio.h>
2. main(int argc, char * argv[])
3. {
4. int i;
5. for (i = 1; i < 10; i++)
6. {
7. printf("%d\n", i);
8. }
9. }
```

R: How many lines of code are there in this program?
C: Looks like nine to me.
R: Look at lines 6 and 8. They really aren't necessary. The program would have the same meaning and be shorter if we remove those two lines.
C: I agree. There's also a difference if we join all the statements together on the same line, or if we count all the function prototypes in the header file. What does this have to do with your tool?
R: Just that we will develop a precise measurement that is consistent with different language standard practices, such as the JDK style guide for Java. Our requirements will specify standards for code counting measurements.
C: Sounds good. I need this tool right away. When can I get it and how much will it cost?
R: We have some cost numbers and a tentative schedule for you. It might be better to wait until we discuss all the tools we have developed requirements for.
C: OK.
R: We also want to develop a tool that will provide a description of the program's call graph.
C: What's that?
R: The call graph tells which functions call which functions. It provides a view of the program's structure and organization. The maintenance people really want this.
C: I can see how it is important. You said “graph.” Do you actually have a graphical output?
R: Not in the first prototype. However, we do have it in our requirements for the second iteration of our tools.
C: Is there a single tool or a set of programs forming a software tool kit?
R: There is a single system. It may be made up of several software tools that can be used either as stand-alone utilities or as part of an integrated system.
C: I like this. It seems like a flexible system.
R: It should be. At least, we hope so.