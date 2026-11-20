

case 3;
case 4;
case 5:
    System.out.println(n);
    break;
case 0:
    System.out.println();
    break;
}

d.
switch (n % 10)
{
    case 0:
    case 2:
    case 4:
    case 6:
    case 8:
        System.out.println("Even");
        break;
    case 1:
    case 3:
    case 5:
    case 7:
        System.out.println("Odd");
        break;
}

20. Suppose the input is 5. What is the value of alpha after the following Java code executes? (Assume that alpha is an int variable and console is a Scanner object initialized to the keyboard.)

```java
alpha = console.nextInt();
switch (alpha)
{
    case 1:
    case 2:
        alpha = alpha + 2;
        break;
    case 4:
        alpha++;
    case 5:
        alpha = 2 * alpha;
    case 6:
        alpha = alpha + 5;
        break;
    default:
        alpha--;
}
```

21. Suppose the input is 3. What is the value of beta after the following Java code executes? (Assume that all variables are declared properly.)

```java
beta = console.nextInt();
switch (beta)
{
    case 3:
        beta = beta + 3;
    case 1:
        beta++;
        break;
    case 5:
        beta = beta + 5;
    case 4:
        beta = beta + 4;
}
```

22. Suppose the input is 6. What is the value of a after the following Java code executes? (Assume that all variables are declared properly.)

```java
a = console.nextInt();
if (a > 0)
    switch (a)
    {
        case 1:
            a = a + 3;
        case 3:
            a++;
            break;
        case 6:
            a = a + 6;
        case 8:
            a = a * 8;
            break;
        default:
            a--;
    }
else
    a = a + 2;
```

23. In the following code, correct any errors that would prevent the program from compiling or running:

```java
public class Errors
{
    public static void main(String[] args)
    {
        int a, b;
        boolean found;
        System.out.print("Enter the first integer: ");
        a = console.nextInt();
        System.out.println();
        System.out.print("Enter the second integer: ");
        b = console.nextInt();
        if a > a * b && 10 < b
            found = 2 * a > b;
        else
        {
            found = 2 * a < b;
            if found
                a = 3;
            c = 15;
            if b
            {
                b = 0;
                a = 1;
            }
        }
    }
}
```

24. The following program contains errors. Correct them so that the program will run and output w = 21.

```java
public class Mystery
{
    static final int ONE = 5;
    public static void main(String[] args)
    {
        int x, y, w, z;
        z = 9;
        if z > 10
            x = 12; y = 5, w = x + y + one;
        else
            x = 12; y = 4, w = x + y + one;
        System.out.println("w = " + w);
    }
}
```

25. Suppose that str1, str2, and str3 are String variables, and str1 = "English", str2 = "Computer Science", and str3 = "Programming". Evaluate the following expressions:

- a. str1.compareTo(str2) >= 0
- b. str1.compareTo("English") != 0
- c. str3.compareTo(str2) < 0
- d. str2.compareTo("Chemistry") >= 0

26. Write the missing statements in the following program so that it prompts the user to input two numbers. If one of the numbers is 0, the program should output a message indicating that both numbers must be nonzero. If the first number is greater than the second number, it outputs the first number divided by the second number; if the first number is less than the second number, it outputs the second number divided by the first number; otherwise, it outputs the product of the numbers. Format your output to two decimal places.

```java
import java.util.*;

public class Exercise26
{
   static Scanner console = new Scanner(System.in);

   public static void main(String[] args)
   {
      double firstNum, secondNum;

      System.out.print("Enter two nonzero numbers: ");
      firstNum = console.nextDouble();
      secondNum = console.nextDouble();
      System.out.println();

      //Missing statements
   }
}
```

## PROGRAMMING EXERCISES

- 1. Write a program that prompts the user to input a number. The program should then output the number and a message saying whether the number is positive, negative, or zero.

- 2. Write a program that prompts the user to input three numbers. The program should then output the numbers in nondecreasing order.

- 3. Write a program that prompts the user to input an integer between 0 and 35. If the number is less than or equal to 9, the program should output the number; otherwise, it should output A for 10, B for 11, C for 12, ..., and Z for 35. (Hint: Use the cast operator, (char) (), for numbers >= 10.)

- 4. The statements in the following program are in incorrect order. Rearrange the statements so that it prompts the user to input the shape type (rectangle, circle, or cylinder), and the appropriate dimension of the shape. The program then outputs the following information about the shape: For a rectangle, it outputs the area and perimeter; for a circle, it outputs the area and circumference; and for a cylinder, it outputs the volume and surface area. After rearranging the statements, your program should be properly indented.

```java
public class Ch4_PreExercise4
{
   public static void main(String[] args)
   {
      System.out.print("Enter the shape type: (rectangle, " 
         + "* circle, cylinder) ");
      shape = console.next();
      System.out.println();

   String shape

   if (shape.compareTo("rectangle") == 0)
   {
      System.out.print("Enter the height of the cylinder: ");
      height = console.nextDouble();
      System.out.println();

      System.out.print("Enter the width of the rectangle: ");
      width = console.nextDouble();
      System.out.println();

      System.out.print("Area of the circle = %.2f%n",
         (PI * Math.pow(radius, 2.0)));

      System.out.print("Perimeter of the rectangle = %.2f%n",
         (2 * (length + width)));
   }
   double length;
   double width;

   else if (shape.compareTo("circle") == 0)
   {
      System.out.print("Enter the length of the rectangle: ");
      length = console.nextDouble();
      System.out.println();

      System.out.print("Volume of the cylinder = %.2f%n",
         (PI * Math.pow(radius, 2.0) * height));
      System.out.print("Circumference of the circle: %.2f%n",
         (2 * PI * radius));
   }
   else if (shape.compareTo("cylinder") == 0)
   {
      double height;
      double radius;

      System.out.print("Enter the radius of the circle: ");
      radius = console.nextDouble();
      System.out.println();

      System.out.print("Enter the radius of the base of " 
         + "the cylinder: ");
      radius = console.nextDouble();
   }
   System.out.println();
   System.out.printf("Area of the rectangle = %.2f%n",
      (length * width));
   System.out.printf("Surface area of the cylinder: %.2f%n",
      (2 * PI * radius * height +
      2 * PI * Math.pow(radius, 2.0)));
   }
   else
   System.out.println("The program does not handle "
   + shape);
   }
   static Scanner console = new Scanner(System.in);
   static final double PI = 3.1416;
   }
   import java.util.*;
```

- 5. Write a program to implement the algorithm you designed in Exercise 17 of Chapter 1.

- 6. In a right triangle, the square of the length of one side is equal to the sum of the squares of the lengths of the other two sides. Write a program that prompts the user to enter the lengths of three sides of a triangle and then outputs a message indicating whether the triangle is a right triangle.

- 7. A box of cookies can hold 24 cookies and a container can hold 75 boxes of cookies. Write a program that prompts the user to enter the total number of cookies. The program then outputs the number of boxes and the number of containers to ship the cookies. Note that each box must contain the specified number of cookies and each container must contain the specified number of boxes. If the last box of cookies contains less than the number of specified cookies, you can discard it, and output the number of leftover cookies. Similarly, if the last container contains less than the number of specified boxes, you can discard it, and output the number of leftover boxes.

- 8. The roots of the quadratic equation ax^2 + bx + c = 0, a != 0 are given by the following formula:

![](img/385f0ac1812333f7bf8ea10e955cbe13_280_0.png)

In this formula, the term b^2 - 4ac is called the discriminant. If b^2 - 4ac = 0, then the equation has a single (repeated) root. If b^2 - 4ac > 0, the equation has two real roots. If b^2 - 4ac < 0, the equation has two complex roots. Write a program that prompts the user to input the value of a (the coefficient of x^2), b (the coefficient of x), and c (the constant term), and outputs the type of roots of the equation. Furthermore, if b^2 - 4ac >= 0, the

