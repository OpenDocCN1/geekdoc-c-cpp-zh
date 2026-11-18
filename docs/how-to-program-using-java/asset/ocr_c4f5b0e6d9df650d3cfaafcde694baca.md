![](bbox=[0.25, 0.08, 0.75, 0.24])

Testing a program thoroughly is just as important as writing the program in the first place. In many ways it is in fact rather more important as an untested program may contain many costly errors. Since the last chapter on testing your programs have made use of more and more features of Java and have become more and more complicated. It is crucial that you always test these complex programs very thoroughly.

This chapter is not intended to provide a complete description of the correct way to test programs. Whole books have been written on testing and a complete description is way beyond the scope of any book on programming. Instead, this chapter gives you some ideas of ways in which you can test your programs and tries to convince you of the importance of testing.

You are already familiar with the idea of a *test plan* made up of a number of *test cases*. This idea translates directly to longer programs; the only thing that needs to be ensured is that the test cases in the plan cover every possible way in which a program can execute, or every possible route through a program. Your programs now include conditional statements and loops and so there are now many different ways in which they can execute; there must be enough test cases to test each of these possible execution routes thoroughly.

The test plans that you have written so far have relied on specifying a set of input values and the expected output values. The programs have been tested on each case and if the actual output matches the expected output in each case the program is said to have passed. The approach is fine for simple and short programs but it is rarely sufficient for more complex programs. A more thorough approach to testing is needed.

Your programs now also make use of classes and these also have to be tested. A class is a building-block that is potentially useful in many programs. Each class that a program makes use of must be properly tested before it is used; there is very little point in writing and testing a program that relies on a class that doesn't work properly. This chapter ends by explaining how to test a class before it is ever used in a program.

# ## Routes through a program

By now your programs will probably be quite complex and there will be many possible routes through. Conditional statements and loops control the possible routes and each provides several possible ways for a program to execute. A test plan must make sure that every possible route through a program is properly tested. This makes first of all that every possibility from each conditional statement must be tested, as must every possible outcome of each loop.