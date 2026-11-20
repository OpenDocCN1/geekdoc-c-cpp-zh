# 4.6 The answer to Exercise 4.6 is as follows:

```
// Exercise 4.6: Calculate.java
// Calculate the sum of the integers from 1 to 10
public class Calculate {
public static void main(String[] args) {
int sum = 0;
int x = 1;

while (x <= 10) { // while x is less than or equal to 10
sum += x; // add x to sum
++x; // increment x
}

System.out.printf("The sum is: %d%n", sum);
}
}
```

The sum is: 55

# 4.7 product = 25, x = 6

# 4.8 Answers: a) Error: The closing right brace of the while statement's body is missing. Correction: Add a closing right brace after the statement ++c;. b) Error: The semicolon after else results in a logic error. The second output statement will always be executed. Correction: Remove the semicolon after else.

4.9 The value of the variable z is never changed in the while statement. Therefore, if the loop-continuation condition (z >= 0) is true, an infinite loop is created. To prevent an infinite loop from occurring, z must be decremented so that it eventually becomes less than 0.

# Exercises

4.10 Compare and contrast the if single-selection statement and the while iteration statement. How are these two statements similar? How are they different?

4.11 Explain what happens when a Java program attempts to divide one integer by another. What happens to the fractional part of the calculation? How can you avoid that outcome?

4.12 Describe the two ways in which control statements can be combined.

4.13 What type of repetition would be appropriate for obtaining an input from the user until the user indicates there is no more input to provide? What type would be appropriate for calculating the factorial of 3? Briefly describe how each of these tasks could be performed.

4.14 If integers x and y are set to 7 and 3, what is the value of x after x += y and x = ++y?

4.15 Identify and correct the errors in each of the following pieces of code. [Note: There may be more than one error in each piece of code.] a) if (age >= 65); System.out.println("Age is greater than or equal to 65"); else System.out.println("Age is less than 65");