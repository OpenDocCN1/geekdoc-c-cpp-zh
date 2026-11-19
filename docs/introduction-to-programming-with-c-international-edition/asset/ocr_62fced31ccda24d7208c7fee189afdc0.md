# Quiz

Answer the quiz for this chapter online at www.cs.armstrong.edu/liang/cpp3e/quiz.html.

# PROGRAMMING EXERCISES

Sections 6.2-6.11

+   **6.1** (Math: Triangular numbers) A triangular number is defined as m(m + 1)/2 for m = 1, 2, ..., and so on. Therefore, the first few numbers are 1, 5, 12, 22, .... Write a function with the following header that returns a triangular number: `int getTriangularNumber(int n)` Write a test program that uses this function to display the first 75 triangular numbers with 5 numbers on each line.

+   **6.2** (Average of digits in an integer) Write a function that computes the average of the digits in an integer. Use the following function header: `double averageDigits(long n)` For example, `averageDigits(936)` returns 6.0 ((9 + 3 + 6)/3). (Hint: Use the % operator to extract digits, and the / operator to remove the extracted digit. For example, to extract 6 from 936, use 936 % 10 = 6. To remove 6 from 936, use 936 / 10 = (93). Use a loop to repeatedly extract and remove the digit until all the digits are extracted. Write a test program that prompts the user to enter an integer and displays the sum of all its digits.

+   **6.3** (Armstrong integer) Write the functions with the following headers: // Return the sum of the cubes of the digits in an integer, // i.e., cubeOfDigits(331) returns 1^3+3^3+1^3=29 `int cubeOfDigits(int num)` // Displays if integer is an Armstrong integer `void isArmstrong(int num, int number)` Use `cubeOfDigits` to implement `isArmstrong`. An integer is an Armstrong integer if the sum of the cubes of its digits is equal to the number itself. Write a test program that prompts the user to enter an integer and reports whether it is an Armstrong integer.

+   **6.4** (Display even digits in an integer) Write a function with the following header to display the even digits in an integer: `void displayEven(int number)` For example, `displayEven(345)` displays 4. Write a test program that prompts the user to enter an integer and displays the even digits in it.

+   **6.5** (Largest of three numbers) Write a function with the following header to display the largest of three numbers: `void displayLargest(double num1, double num2, double num3)` Write a test program that prompts the user to enter three numbers and invokes the function to display the largest of them.