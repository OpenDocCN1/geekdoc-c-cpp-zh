Because 5 is entered before 6, the error must have happened when str1[0] was changed. By pausing the program at this point, we can investigate the root cause of the error. Our debugging steps are as follows:

+   - Execute the program step by step, observe str1 and str2 before str2 is input.
+   - Insert a data breakpoint to watch str1[0].
+   - Type in all input data at once in the console in tracing mode.
+   - Execute Go command and wait for the moment data breakpoint is encountered, which is also the moment error occurs.

# 7.6.4.3 Tracing and debugging

# 7.6.4.3.1 Inspect contents of array str1 and str2 before str2 is assigned a value

As shown in Figure 7.93, the content of str1 is its initial value. However, the content of str2 is weird. This is because the IDE stops the displaying of character array upon seeing the terminating character. The length of str2 is 4, which corresponds to two Chinese characters, “烫烫” (recall that a Chinese character takes up 2 bytes).

![](bbox=[0.1, 0.42, 0.83, 0.74])

Figure 7.93: Debugging using data breakpoint step 1.

# 7.6.4.3.2 Insert data breakpoint

As shown in Figure 7.94, we select the breakpoints sub-menu in the menu “Edit” and choose the “Data” tab. After that, we enter the expression to be watched, str1[0], in the text area, “Enter the expression to be evaluated.” The IDE then automatically completes other configurations and adds a breakpoint at the end of the program.