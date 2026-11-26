# # Lesson 6. Controlling Program Flow

Most applications behave differently in different situations and with different user input. To program an application to respond differently, you need to code conditional statements that execute different code segments in different situations.

In this lesson, you find out

+   - How to make your program behave differently in certain conditions
+   - How to execute a segment of code repeatedly in a loop
+   - How to better control the flow of execution in a loop

# ## Conditional Execution Using if...else

Programs you have seen and composed thus far have a serial order of execution: from the top down. Every line has been executed, with no line ever ignored. However, serial execution of all lines of code in a top-down fashion rarely happens in applications.

Say that you want a program that multiplies two numbers if the user presses [symbol] or adds the numbers if the user presses anything else.

As you can see in Figure 6.1, not all code paths are executed in every run. If the user presses [symbol], the code that multiplies the two numbers is executed. If the user enters anything other than [symbol], the code that performs addition is executed. There is never a situation where both operations are executed.