
## 5. Are the identifiers firstName and FirstName the same?

## 6. Evaluate the following expressions:

- a. 25 / 3
- b. 20 - 12 / 4 * 2;
- c. 32 % 7
- d. 3 - 5 % 7
- e. 18.0 / 4
- f. 28 - 5 / 2.0
- g. 17 + 5 % 2 - 3
- h. 15.0 + 3.0 * 2.0 / 5.0

## 7. If x = 5, y = 6, z = 4, and w = 3.5, evaluate each of the following expressions, if possible. If it is not possible, state the reason.

- a. (x + z) % y
- b. (x + y) % w
- c. (y + w) % x
- d. (x + y) * w
- e. (x % y) % z
- f. (y % z) % x
- g. (x * z) % y
- h. ((x * y) * w) * z

## 8. Given:
int num1, num2, newNum;
double x, y;

Which of the following assignments are valid? If an assignment is not valid, state the reason. When not given, assume that each variable is declared.

- a. num1 = 35;
- b. newNum = num1 - num2;
- c. num1 = 5; num2 = 2 + num1; num1 = num2 / 3;
- d. num1 * num2 = newNum;
- e. x = 12 * num1 - 15.3;
- f. num1 * 2 = newNum + num2;
- g. x / y = x * y;
- h. num2 = num1 % 2.0;
- i. newNum = (int) (x) % 5;
- j. x = x + y - 5;
- k. newNum = num1 + (int) (4.6 / 2);

## 9. Do a walk-through to find the value assigned to e. Assume that all variables are properly declared.

```
a = 3;
b = 4;
c = (a % b) * 6;
d = c / b;
e = (a + b + c + d) / 4;
```

## 10. Which of the following variable declarations are correct? If a variable declaration is not correct, give the reason(s) and provide the correct variable declaration.

```
n = 12; //line 1
char letter = ; //line 2
int one = 5, two; //line 3
double x, y, z; //line 4
```

## 11. Which of the following are valid Java assignment statements? Assume that i, x, and percent are double variables.

- a. i = i + 5;
- b. x + 2 = x;
- c. x = 2.5 * x;
- d. percent = 10%

## 12. Write Java statements that accomplish the following.

- a. Declare int variables x and y.
- b. Initialize an int variable x to 10 and a char variable ch to 'B'.
- c. Update the value of an int variable x by adding 5 to it.
- d. Declare and initialize a double variable payRate to 12.50.
- e. Copy the value of an int variable firstNum into an int variable tempNum.
- f. Swap the contents of the int variables x and y. (Declare additional variables, if necessary.)
- g. Suppose x and y are double variables. Output the contents of x, y, and the expression x + 12 / y - 18.
- h. Declare a char variable grade and set the value of grade to 'A'.
- i. Declare int variables to store four integers.
- j. Copy the value of a double variable w to the nearest integer into an int variable x.

## 13. Write each of the following as a Java expression.

- a. 32 times a plus b
- b. The character that represents 8
- c. The string that represents the name Julie Nelson.
- d. (b^2 - 4ac) / 2a
- e. (a + b) / c(ef) - gh
- f. (-b + (b^2 - 4ac)) / 2a

## 14. Suppose x, y, z, and w are int variables. What value is assigned to each variable after the last statement executes?

```
x = 5;
y = 3;
z = x + y - z;
y = x - y + 3;
z = z - x + y + z;
w = z + 2 * y + z;
z = x - z;
z += w;
```

## 15. Suppose x, y, and z are int variables and w and t are double variables. What is the value of each variable after the last statement executes?

```
x = 17;
y = 15;
x = x + y / 4;
z = x % 3 + 4;
w = 17 / 3 + 6.5;
t = x / 4.0 + 15 % 4 - 3.5;
```

## 16. Suppose x and y are int variables and x = 25 and y = 35. What is the output of each of the following statements?

- a. System.out.print(x + " + " + y);
- b. System.out.println(x + "" + y);

## 17. Suppose x, y, and z are int variables and x = 2, y = 5, and z = 6. What is the output of each of the following statements?

- a. System.out.println("x = " + x + ", y = " + y + ", z = " + z);
- b. System.out.println("x + y = " + (x + y));
- c. System.out.println("Sum of " + x + " and " + z + " is " + (x + z));
- d. System.out.println("z / x = " + (z / x));
- e. System.out.println("2 times " + x + " = " + (2 * x));

## 18. What is the output of the following statements? Suppose a and b are int variables, c is a double variable, and a = 13, b = 5, and c = 17.5.

- a. System.out.println(a + b - c);
- b. System.out.println(15 / 2 + c);
- c. System.out.println(a / (double) (b + 2 * c));
- d. System.out.println(14 % 3 + 6.3 + b / a);
- e. System.out.println((int) (c) % 5 + a - b);
- f. System.out.println(13.5 / 2 + 4.0 * 3.5 + 18);

## 19. Write Java statements that accomplish the following:

- a. Outputs the newline character.
- b. Outputs the tab character.
- c. Outputs a double quotation mark.

## 20. Which of the following are correct Java statements?

- a. System.out.println("Hello There!");
- b. System.out.println("Hello");
     ("There");
- c. System.out.println("Hello" +
     "There");
- d. System.out.println("Hello There!");

## 21. Give meaningful identifiers for the following variables:

- a. A variable to store the first name of a student.
- b. A variable to store the discounted price of an item.
- c. A variable to store the number of juice bottles.
- d. A variable to store the number of miles traveled.
- e. A variable to store the highest test score.

## 22. Write Java statements to do the following:

- a. Declare int variable num1 and num2.
- b. Prompt the user to input two numbers.
- c. Input the first number in num1 and the second number in num2.
- d. Output num1, num2, and 2 times num1 minus num2. Your output must identify each number and the expression.

## 23. The following program has syntax errors. Correct them. On each successive line, assume that any preceding error has been corrected. After you have corrected the syntax errors, type and compile the program to check if all errors have been found.

```
public class Exercise23
{
   static final int SECRET_NUM = 11,213;
   static final float PAY_RATE = 18.35
   public void main(String[] arg)
   {
      int one, two;
      double first, second;

      one = 18;
      two = 11;

      first = 25;
      second = first * three;
      second = 2 * SECRET_NUM;
      SECRET_NUM = SECRET_NUM + 3;
      System.out.println(first + " " + second + " " + SECRET_NUM);
      paycheck = hoursWorked * PAY_RATE
   } System.out.println("Wages = " paycheck);
}
```

## 24. The following program has syntax errors. Correct them. On each successive line, assume that any preceding error has been corrected. import java.util.*;

```
import java.util.*;

public class Exercise24
{
   static Scanner console = new Scanner(System.in);
   public static void main(String[] args)
   {
      int temp;
      String first;
      System.out.print("Enter first name: ");
      first = next();
      System.out.println();
      System.out.print("Enter last name: ");
      Last = console.next();
      System.out.println();
      System.out.print("Enter today's temperature: ");
      temperature = nextInt();
      System.out.println();
      System.out.println(first + " " + " - " last
      + " today's temperature is: "
      + temperature);
   }
}
```

## 25. The following program has syntax errors. Correct them. On each successive line, assume that any preceding error has been corrected. After you have corrected the syntax errors, type and compile the program to check if all errors have been found.

```
public class Exercise25
{
   static final char STAR = '*'
   static final int PRIME = 71;
   public static void main(String[] arg)
   {
       count = 1;
       sum = count + PRIME;
       x := 25.67;
       newNum = count * ONE + 2;
       sum + count = sum;
       x = x + sum * COUNT;
       System.out.println(" count = " + count + ", sum = "
               + sum + ", PRIME = " + Prime);
   }
}
```

## 26. What action must be taken, before a variable can be used in a program?

## 27. Explain why the class String need not be explicitly imported in a program using an import statement.

## 28. Write equivalent compound statements for the following, if possible.

- a. x = 2 * x;
- b. x = x + y - 2;
- c. sum = sum + num;
- d. z = z * x + 2 * z;
- e. y = y / (x + 5);

## 29. Write the following compound statements as equivalent simple statements.

- a. x += 5 - z;
- b. y *= 2 * x + 5 - z;
- c. w += 2 * z + 4;
- d. x -= z + y - t;
- e. sum += num;
- f. x /= y - 2;

## 30. Suppose a, b, and c are int variables and a = 5 and b = 6. What value is assigned to each variable after each statement executes? If a variable is undefined at a particular statement, report UND (undefined).

- a = (b++) + 3;
- c = 2 * a + ++(++b);
- b = 2 * (++c) - (a++);

## 31. Suppose a, b, and sum are int variables and c is a double variable. What value is assigned to each variable after each statement executes? Suppose a = 3, b = 5, and c = 14.1.
