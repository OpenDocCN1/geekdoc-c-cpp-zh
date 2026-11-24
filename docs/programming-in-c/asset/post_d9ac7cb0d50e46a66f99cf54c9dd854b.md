
## Flowchart vs. Pseudo-code

### Flowchart

Flowchart is easy to understand and explain. Since it occupies a lot of space it is not suitable for large programs. Sometimes, the designers are forced to omit steps in order to fit it on a page. Hence, professional programmers do not prefer flowcharts.

### Pseudo-code

Pseudo-code is easy to develop and maintain. It can be developed using C language constructs by a C programmer, using Java language constructs by a Java programmer. If we do so, it reduces the time taken for the conversion of an algorithm to a program code later. The pseudo-code occupies less space and takes less time for documenting. But, if not properly indented and aligned while writing, it may be difficult to understand the program logic. However, modern and professional programmers use pseudo-code to document the design of the program. Nevertheless, it is reiterated that the program development should follow the four steps given below:

- Defining the problem and documenting in natural language (English)
- Designing a solution algorithmically and documenting the algorithm
- Writing the program
- Testing the program

## TESTING THE ALGORITHM

When an algorithm has been developed, it has to be tested with selected inputs. For this purpose, one has to determine what the expected output for each input is. The inputs are nothing but data, which are to be supplied for execution of a program. The output is the information or decision conveyed by the computer. Therefore, an algorithm consists of data or inputs, a procedure which uses the data and leads you to a conclusion and, lastly, the communication of the conclusion / decision / information. If we look at the example of the right-angled triangle, the sides of the triangle are inputs; checking the square root of the sum of the square of two sides with the third side, is the procedure and the conclusion whether the given triangle is right-angled or not is the output. In the above, if we give the input as 3, 4, 5, the output will be as per step 10. If we give input as 4, 5, 6, we will get output as per step 9. Therefore, testing is confirming that the actual output is same as expected. Using a pencil and paper and noting down what happens at each step can test algorithms.

### Some simple rules governing algorithms

- The steps in the algorithm shall be convertible to computer instructions. Each step in the algorithm may be converted to one or more instructions in the computer language.
- The steps shall be definite. They shall not be ambiguous. It can not contain vague statements or inconclusive statements such as dividing zero by zero.
- The steps shall be implementable manually by a human being.
- An algorithm may receive zero or more inputs
- The result of an algorithm is production of one or more output. It has to deliver an output in whatever form it may be.
- An algorithm shall terminate at some point in time. It shall not contain any endless loop.
- An algorithm has to be well structured with the first instruction on top of the program.
- It may contain alternate end points depending on some context, but must definitely end
- An algorithm should be validated by chosen sample inputs. It should be possible to prove that the algorithm solves the problem correctly with valid and invalid inputs.

## PROGRAM DESIGN AND IMPLEMENTATION ISSUES

### Top Down and Bottom Up Designs

Any problem can be dealt with in two ways, viz. top down or bottom up. A simple example is given here to illustrate the concept. Sorting an array of numbers involves the following:

- Comparison
- Exchange

At the top level, an algorithm has to be formulated to carry out sorting using the above operations. We will not bother at this stage as to how to implement these two operations. Once the algorithm is confirmed, the algorithms for comparison and exchange are formulated, before implementation of the entire algorithm. Therefore, in this approach, one begins from the top level without bothering about the minute details for implementation to start with.

The bottom up approach is just the reverse. The lower level tasks are carried out first and then integrated to provide the solution. In this method, lower level structures of the program are developed first and then progressively higher-level structures are created. Here, the algorithms for exchange and comparison will be formulated before formulating the algorithm for the whole problem.

Therefore, either of the top down or bottom up methodology has to be adopted for dividing the problem into smaller modules and then solving it. In the top down methodology, the overall structure is defined before getting into details. But in the bottom up approach, the details are worked out first before defining the overall structure. The former is practised in commercial software development projects. It is the preferred approach.

### Data Organization and Data Structures

Data is as important as the program or the procedure. Every program can operate only on a specific set of well-defined data elements. Such data elements and their range should be determined before the program development starts. The most important task at this stage is to determine the data structure, i.e., type of data elements and how these are organized. Most programming languages support integers, floating-point numbers and other derived data types. It is therefore, essential to determine the data types that a program will support. No program can work for all data types. Therefore, adequate attention should be paid to the design of the data structure for each program.

## Construction of Loops

Loops are very handy when dealing with repetitive calculations. For instance, if one has to find the sum of the first 'n' natural numbers, it will be tiresome even for a computer to do it without the use of loops. If 100 numbers are to be added without loops, this will require 100 instructions with one addition at a time or one instruction with 100 data to be added at one go. However, with the help of a loop, it can be achieved in the following manner:

```
Initial value of sum = 0
Initial value of number = 1
Repeat the following 100 times:
sum = sum + number; number = number + 1
```

Loops make for easier programming and save on the number of instructions. Therefore, they are used in all programming languages. Loops are to be constructed with clear initial conditions and clear terminating conditions.

### Initial Conditions

Initial conditions are those with which the loop starts the execution. Normally, variables are assigned to keep a count of the number of iterations the loop has to perform. The initial condition may be specified as 0,1,100 etc. The variable is assigned an initial value with which the loop has to begin the execution. The initial condition in the example just seen was: number = 1.

### Terminating Condition

This is the most important requirement in a loop. A loop must be terminated at some stage. It is not uncommon to have programs with endless loops, leading to a situation where the system has to be shut down and restarted. Therefore, there should be a condition to check, at which a loop must terminate itself if it does not satisfy a condition. It is the responsibility of a programmer to see that when a loop progresses, if at any stage, a condition of the loop is not satisfied, the loop terminates itself.

Loops can be constructed in two ways. It may start with an initial value of 1 for variable, i.e., number = 1, when the sum of 100 natural numbers were to be found, as in the example above. We had initialized another variable, sum = 0. Now, the number, i.e., 1, is added to the sum. In the next iteration, the number is incremented by 1. Then again, the number should be added to the sum. Thus, the loop has to be executed till the number is equal to 100. Therefore, we can specify the terminating condition as **number < 100**. This is a clear terminating condition.

- Initial condition, e.g., number = 1.
- Increment or decrement after every operation, e.g., number = number + 1.
- Check whether condition is true to continue the loop, e.g., number <= 100; or else the loop is terminated.

If the condition is met, execute the loop again. If not, stop the execution. Instead of incrementing, the loop can also be built to decrement after every operation.
