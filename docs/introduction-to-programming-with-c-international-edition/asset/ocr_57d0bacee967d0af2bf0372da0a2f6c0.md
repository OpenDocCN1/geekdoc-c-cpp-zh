```
Enter weight in pounds: 140
Enter feet: 5
Enter inches: 10
BMI is 20.08770275404553
Normal
```

*3.7 (Sort three integers) Write a program that prompts the user to enter three integers and display the integers in non-decreasing order.

*3.8 (Comparing Integers) Write a program that prompts the user to enter the edges of a triangle and compares them. If all edges are equal, display Equilateral Triangle; if only two edges are equal, display Isosceles Triangle and if none of the edges are equal, display Scalene Triangle.

# Sections 3.9-3.16

*3.9 (Display the day and remaining hours) Write a program that prompts the user to enter the day number of a week and hours passed, and displays the day and remaining hours. For example, if the user entered day number 1 and hours passed 20, the program should display Today is Sunday and Remaining Hours: 4. If the user entered day number 7 and hours passed 2, the program should display Today is Saturday and Remaining Hours: 22.

3.10 (Game: multiplication quiz) Listing 3.4, SubtractionQuiz.cpp, randomly generates a subtraction question. Revise the program to randomly generate a multiplication question with two integers less than 50.

*3.11 (Loan Interest Rates) A bank uses the following function to calculate the rate of interest (in percentage) for a particular loan amount (in lakhs of dollars).

```
r(a) = {
  15, if 0.1 < a <= 1
  13.5, if 1 < a <= 5
  12.5, if 5 < a <= 10
  11.0, if 10 < a <= 50
}
```

Write a program that prompts the user to enter the amount of the loan and displays the rate of interest. If the amount is less than $10,000 or more than $500,000, display a message “Loan cannot be provided.”

3.12 (Game: Even or Odd) Write a program that lets the user guess whether a randomly generated integer would be even or odd. The program randomly generates an integer and divides it by 2. The integer is even if the remainder is 0, otherwise odd. The program prompts the user to enter a guess and reports whether the guess is correct or incorrect.

*3.13 (Financial application: compute taxes) Listing 3.3, ComputeTax.cpp, gives the source code to compute taxes for single filers. Complete Listing 3.3 to give the complete source code.

**3.14 (Game: Prediction) Write a program that generates a random two-digit integer. The program prompts the user to predict the generated number by entering a two-digit integer, and then determines the accuracy of the user’s prediction according to the following rules:

If the user’s prediction matches the generated number exactly, the accuracy is 100%. If one digit in the user’s predicted number matches a digit in the generated number, the accuracy is 50%. If none of the digits in user’s predicted number matches with the generated number, the accuracy is 0%.

*3.15 (Game: scissor, rock, paper) Write a program that plays the popular scissor, rock, paper game. (A scissor can cut a paper, a rock can knock a scissor, and a paper can