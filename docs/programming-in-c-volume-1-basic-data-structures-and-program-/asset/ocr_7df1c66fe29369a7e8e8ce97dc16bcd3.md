# Example 5.21 Chickens and rabbits in the same cage

We have solved this problem using while before and now we are going to solve it using for as shown in Figure 5.76. It is clear that this implementation is simpler. As the code implementation is trivial, we will omit it here.

| Second refinement | Third refinement |
| :--- | :--- |
| int x=1, y=1 | int x=1, y=1 |
| while (x<35 ) | for(x=1; x<35; x++) |
| while (y<35 ) | for(y=1; y<35; y++) |
| if x+y=35 and 2x+4y=94 | { |
| Output x and y | if (x+y=35&&2*x+4*y=94) |
| increase y by 1 | printf("%d%d",x,y); |
| increase x by 1 | } |

Figure 5.76: Solving chickens and rabbits in the same cage problem using loops.

# Think and discuss The value of the loop control variable after the loop terminates

What are the values of x and y after the for loop ends?

Discuss: Each for loop is executed 34 times; therefore, both values are 35 after the loop terminates. In other words, the program did some meaningless work after obtaining the result. How should we enhance this? Can we use the interruption mechanism in multiple branch structure here to jump out of the loop in time? We will cover how to jump out of the loop after certain conditions are met in the section "Interruption of Loops."

# 5.8 Infinite loops

# 5.8.1 Infinite loops in practice

In the example of printing numbers with a pattern using while loop, the loop body will be executed many times if we did not initialize the loop control variable. Similarly, can a loop be executed forever without being terminated?

We have also seen the problem called "things whose number is unknown" in the chapter "Algorithms." It was solved using loops, so the three key elements should exist as shown in Figure 5.77. Based on the pseudo code, it is trivial to find out the initial value and the increment. Nonetheless, the problem did not restrict the number of solutions and there might be multiple solutions. Following this logic, the loop should be executed forever. In this case, what is the execution condition of the loop?

In this problem, the execution condition is "always true" and the number of iterations is unlimited. Hence, there should be a mechanism to enable such infinite loops.