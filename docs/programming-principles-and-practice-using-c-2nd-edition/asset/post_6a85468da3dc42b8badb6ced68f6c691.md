
## Review

- 1. What is a computation?
- 2. What do we mean by inputs and outputs to a computation? Give examples.
- 3. What are the three requirements a programmer should keep in mind when expressing computations?
- 4. What does an expression do?
- 5. What is the difference between a statement and an expression, as described in this chapter?
- 6. What is an lvalue? List the operators that require an lvalue. Why do these operators, and not the others, require an lvalue?
- 7. What is a constant expression?
- 8. What is a literal?
- 9. What is a symbolic constant and why do we use them?
- 10. What is a magic constant? Give examples.
- 11. What are some operators that we can use for integers and floating-point values?
- 12. What operators can be used on integers but not on floating-point numbers?
- 13. What are some operators that can be used for strings?
- 14. When would a programmer prefer a switch-statement to an if-statement?
- 15. What are some common problems with switch-statements?
- 16. What is the function of each part of the header line in a for-loop, and in what sequence are they executed?
- 17. When should the for-loop be used and when should the while-loop be used?
- 18. How do you print the numeric value of a char?
- 19. Describe what the line char foo(int x) means in a function definition.
- 20. When should you define a separate function for part of a program? List reasons.
- 21. What can you do to an int that you cannot do to a string?
- 22. What can you do to a string that you cannot do to an int?
- 23. What is the index of the third element of a vector?
- 24. How do you write a for-loop that prints every element of a vector?
- 25. What does vector<char> alphabet(26); do?
- 26. Describe what push_back() does to a vector.
- 27. What does vector’s member function size() do?
- 28. What makes vector so popular/useful?
- 29. How do you sort the elements of a vector?

## Terms

- abstraction
- computation
- computational statement
- declaration
- definition
- divide and conquer
- else
- expression
- for-statement
- range-for-statement
- function
- if-statement
- increment
- input
- iteration
- loop
- lvalue
- member function
- output
- push_back()
- repetition
- rvalue
- selection
- size()
- sort()
- statement
- switch-statement
- vector
- while-statement

## Exercises

- 1. If you haven't already, do the **Try this** exercises from this chapter.
- 2. If we define the median of a sequence as "a number so that exactly as many elements come before it in the sequence as come after it," fix the program in §4.6.3 so that it always prints out a median. Hint: A median need not be an element of the sequence.
- 3. Read a sequence of double values into a vector. Think of each value as the distance between two cities along a given route. Compute and print the total distance (the sum of all distances). Find and print the smallest and greatest distance between two neighboring cities. Find and print the mean distance between two neighboring cities.
- 4. Write a program to play a numbers guessing game. The user thinks of a number between 1 and 100 and your program asks questions to figure out what the number is (e.g., "Is the number you are thinking of less than 50?"). Your program should be able to identify the number after asking no more than seven questions. Hint: Use the < and <= operators and the if-else construct.
- 5. Write a program that performs as a very simple calculator. Your calculator should be able to handle the four basic math operations – add, subtract, multiply, and divide – on two input values. Your program should prompt the user to enter three arguments: two double values and a character to represent an operation. If the entry arguments are 35.6, 24.1, and '+', the program output should be The sum of 35.6 and 24.1 is 59.7. In Chapter 6 we look at a much more sophisticated simple calculator.
- 6. Make a vector holding the ten string values "zero", "one", ... "nine". Use that in a program that converts a digit to its corresponding spelled-out value; e.g., the input 7 gives the output seven. Have the same program, using the same input loop, convert spelled-out numbers into their digit form, e.g., the input seven gives the output 7.
- 7. Modify the “mini calculator” from exercise 5 to accept (just) single-digit numbers written as either digits or spelled out.
- 8. There is an old story about the emperor who wanted to thank the inventor of the game of chess and asked the inventor to name his reward. The inventor asked for one grain of rice for the first square, 2 for the second, 4 for the third, and so on, doubling for each of the 64 squares. That may sound modest, but there wasn’t that much rice in the empire! Write a program to calculate how many squares are required to give the inventor at least 1000 grains of rice, at least 1,000,000 grains, and at least 1,000,000,000 grains. You’ll need a loop, of course, and probably an int to keep track of which square you are at, an int to keep the number of grains on the current square, and an int to keep track of the grains on all previous squares. We suggest that you write out the value of all your variables for each iteration of the loop so that you can see what’s going on.
- 9. Try to calculate the number of rice grains that the inventor asked for in exercise 8 above. You’ll find that the number is so large that it won’t fit in an int or a double. Observe what happens when the number gets too large to represent exactly as an int and as a double. What is the largest number of squares for which you can calculate the exact number of grains (using an int)? What is the largest number of squares for which you can calculate the approximate number of grains (using a double)?
- 10. Write a program that plays the game “Rock, Paper, Scissors.” If you are not familiar with the game do some research (e.g., on the web using Google). Research is a common task for programmers. Use a switch-statement to solve this exercise. Also, the machine should give random answers (i.e., select the next rock, paper, or scissors randomly). Real randomness is too hard to provide just now, so just build a vector with a sequence of values to be used as “the next value.” If you build the vector into the program, it will always play the same game, so maybe you should let the user enter some values. Try variations to make it less easy for the user to guess which move the machine will make next.
- 11. Create a program to find all the prime numbers between 1 and 100. One way to do this is to write a function that will check if a number is prime (i.e., see if the number can be divided by a prime number smaller than itself) using a vector of primes in order (so that if the vector is called primes, primes[0]==2, primes[1]==3, primes[2]==5, etc.). Then write a loop that goes from 1 to 100, checks each number to see if it is a prime, and stores each prime found in a vector. Write another loop that lists the primes you found. You might check your result by comparing your vector of prime numbers with primes. Consider 2 the first prime.
- 12. Modify the program described in the previous exercise to take an input value max and then find all prime numbers from 1 to max.
- 13. Create a program to find all the prime numbers between 1 and 100. There is a classic method for doing this, called the “Sieve of Eratosthenes.” If you don’t know that method, get on the web and look it up. Write your program using this method.
- 14. Modify the program described in the previous exercise to take an input value max and then find all prime numbers from 1 to max.
- 15. Write a program that takes an input value n and then finds the first n primes.
- 16. In the drill, you wrote a program that, given a series of numbers, found the max and min of that series. The number that appears the most times in a sequence is called the mode. Create a program that finds the mode of a set of positive integers.
- 17. Write a program that finds the min, max, and mode of a sequence of strings.
- 18. Write a program to solve quadratic equations. A quadratic equation is of the form

    ax^2 + bx + c = 0

    If you don’t know the quadratic formula for solving such an expression, do some research. Remember, researching how to solve a problem is often necessary before a programmer can teach the computer how to solve it. Use doubles for the user inputs for a, b, and c. Since there are two solutions to a quadratic equation, output both x1 and x2.
- 19. Write a program where you first enter a set of name-and-value pairs, such as joe 17 and Barbara 22. For each pair, add the name to a vector called names and the number to a vector called scores (in corresponding positions, so that if names[7]=="Joe" then scores[7]==17). Terminate input with NoName 0. Check that each name is unique and terminate with an error message if a name is entered twice. Write out all the (name,score) pairs, one per line.
- 20. Modify the program from exercise 19 so that when you enter a name, the program will output the corresponding score or name not found.
- 21. Modify the program from exercise 19 so that when you enter an integer, the program will output all the names with that score or score not found.

## Postscript

From a philosophical point of view, you can now do everything that can be done using a computer – the rest is details! Among other things, this shows the value
