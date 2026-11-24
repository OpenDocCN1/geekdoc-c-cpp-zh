
safe conversions are often manageable in small programs and for experienced programmers. They can be a source of errors in larger programs, though, and a significant cause of problems for novice programmers. However, compilers can warn about narrowing conversions – and many do.

So what should you do if you think that a conversion might lead to a bad value? You simply check the value before assigning as we did in the first example in this section. See §5.6.4 and §7.5 for a simplified way of doing such checking.

## Drill

After each step of this drill, run your program to make sure it is really doing what you expect it to. Keep a list of what mistakes you make so that you can try to avoid those in the future.

- 1. This drill is to write a program that produces a simple form letter based on user input. Begin by typing the code from §3.1 prompting a user to enter his or her first name and writing “Hello, first_name” where first_name is the name entered by the user. Then modify your code as follows: change the prompt to “Enter the name of the person you want to write to” and change the output to “Dear first_name,”. Don’t forget the comma.

- 2. Add an introductory line or two, like “How are you? I am fine. I miss you.” Be sure to indent the first line. Add a few more lines of your choosing – it’s your letter.

- 3. Now prompt the user for the name of another friend, and store it in friend_name. Add a line to your letter: “Have you seen friend_name lately?”

- 4. Declare a char variable called friend_sex and initialize its value to 0. Prompt the user to enter an m if the friend is male and an f if the friend is female. Assign the value entered to the variable friend_sex. Then use two if-statements to write the following:
- If the friend is male, write “If you see friend_name please ask him to call me.”
- If the friend is female, write “If you see friend_name please ask her to call me.”

- 5. Prompt the user to enter the age of the recipient and assign it to an int variable age. Have your program write “I hear you just had a birthday and you are age years old.” If age is 0 or less or 110 or more, call error(“you’re kidding!”).

- 6. Add this to your letter:
- If your friend is under 12, write “Next year you will be age+1.”
- If your friend is 17, write “Next year you will be able to vote.”
- If your friend is over 70, write “I hope you are enjoying retirement.”
- Check your program to make sure it responds appropriately to each kind of value.

- 7. Add “Yours sincerely,” followed by two blank lines for a signature, followed by your name.

## Review

- 1. What is meant by the term prompt?
- 2. Which operator do you use to read into a variable?
- 3. If you want the user to input an integer value into your program for a variable named number, what are two lines of code you could write to ask the user to do it and to input the value into your program?
- 4. What is ‘n’ called and what purpose does it serve?
- 5. What terminates input into a string?
- 6. What terminates input into an integer?
- 7. How would you write
cout << "Hello, ";
cout << first_name;
cout << "!\n";
as a single line of code?
- 8. What is an object?
- 9. What is a literal?
- 10. What kinds of literals are there?
- 11. What is a variable?
- 12. What are typical sizes for a char, an int, and a double?
- 13. What measures do we use for the size of small entities in memory, such as ints and strings?
- 14. What is the difference between = and ==?
- 15. What is a definition?
- 16. What is an initialization and how does it differ from an assignment?
- 17. What is string concatenation and how do you make it work in C++?

- 18. Which of the following are legal names in C++? If a name is not legal, why not?

| This_little_pig | This_1_is_fine | 2_For_1_special |
|---|---|---|
| latest thing | the_$12_method number | _this_is_ok correct? |
| MiniMineMine | | |

- 19. Give five examples of legal names that you shouldn't use because they are likely to cause confusion.
- 20. What are some good rules for choosing names?
- 21. What is type safety and why is it important?
- 22. Why can conversion from double to int be a bad thing?
- 23. Define a rule to help decide if a conversion from one type to another is safe or unsafe.

## Terms

| assignment | definition | operation |
| :--- | :--- | :--- |
| cin | increment | operator |
| concatenation | initialization | type |
| conversion | name | type safety |
| declaration | narrowing | value |
| decrement | object | variable |

## Exercises

- 1. If you haven't done so already, do the Try this exercises from this chapter.
- 2. Write a program in C++ that converts from miles to kilometers. Your program should have a reasonable prompt for the user to enter a number of miles. Hint: There are 1.609 kilometers to the mile.
- 3. Write a program that doesn't do anything, but declares a number of variables with legal and illegal names (such as int double = 0;), so that you can see how the compiler reacts.
- 4. Write a program that prompts the user to enter two integer values. Store these values in int variables named val1 and val2. Write your program to determine the smallest, largest, sum, difference, product, and ratio of these values and report them to the user.
- 5. Modify the program above to ask the user to enter floating-point values and store them in double variables. Compare the outputs of the two programs for some inputs of your choice. Are the results the same? Should they be? What's the difference?
- 6. Write a program that prompts the user to enter three integer values, and then outputs the values in numerical sequence separated by commas. So, if the user enters the values 10 4 6, the output should be 4, 6, 10. If two values are the same, they should just be ordered together. So, the input 4 5 4 should give 4, 4, 5.
- 7. Do exercise 6, but with three string values. So, if the user enters the values "Steinbeck", "Hemingway", "Fitzgerald", the output should be "Fitzgerald, Hemingway, Steinbeck".

- 8. Write a program to test an integer value to determine if it is odd or even. As always, make sure your output is clear and complete. In other words, don’t just output “yes” or “no.” Your output should stand alone, like “The value 4 is an even number.” Hint: See the remainder (modulo) operator in §3.4.

- 9. Write a program that converts spelled-out numbers such as “zero” and “two” into digits, such as 0 and 2. When the user inputs a number, the program should print out the corresponding digit. Do it for the values 0, 1, 2, 3, and 4 and write out “not a number I know” if the user enters something that doesn’t correspond, such as “stupid computer!”

- 10. Write a program that takes an operation followed by two operands and outputs the result. For example:

```
+ 100 3.14
* 4 5
```

Read the operation into a string called operation and use an if-statement to figure out which operation the user wants, for example, if (operation=="+"). Read the operands into variables of type double. Implement this for operations called +, -, *, /, plus, minus, mul, and div with their obvious meanings.

- 11. Write a program that prompts the user to enter some number of pennies (1-cent coins), nickels (5-cent coins), dimes (10-cent coins), quarters (25-cent coins), half dollars (50-cent coins), and one-dollar coins (100-cent coins). Query the user separately for the number of each size coin, e.g., “How many pennies do you have?” Then your program should print out something like this:

You have 23 pennies.
You have 17 nickels.
You have 14 dimes.
You have 7 quarters.
You have 3 half dollars.

The value of all of your coins is 573 cents.
You may have to use your imagination to get the numbers to add up right-justified, but try; it can be done. Make some improvements: if only one of a coin is reported, make the output grammatically correct, e.g., “14 dimes” and “1 dime” (not “1 dimes”). Also, report the sum in dollars and cents, i.e., $5.73 instead of 573 cents.
