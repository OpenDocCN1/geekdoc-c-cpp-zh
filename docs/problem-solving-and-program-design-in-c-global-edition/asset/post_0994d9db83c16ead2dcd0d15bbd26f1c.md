
## FIGURE 2.19 A Program That Produces Incorrect Results Due to & Omission

```c
#include <stdio.h>

int
main(void)
{
   int first, second, sum;

   printf("Enter two integers> ");
   scanf("%d%d", first, second); /* ERROR! should be &first, &second */
   sum = first + second;
   printf("%d + %d = %d\n", first, second, sum);

   return (0);
}
```

Enter two integers> 14 3
5971289 + 5971297 = 11942586

comparing its output to calculated results. You can prevent logic errors by carefully desk checking the algorithm and the program before you type it in.

Because debugging can be time-consuming, plan your program solutions carefully and desk check them to eliminate bugs early. If you are unsure of the syntax for a particular statement, look it up in the text or in the syntax guide printed on the inside back covers. Following this approach will save time and avoid trouble.

## Chapter Review

- 1. Every C program has preprocessor directives and a main function. The main function contains variable declarations and executable statements.
- 2. Variable names must begin with a letter or an underscore (the latter is not recommended) and consist of letters, digits, and underscore symbols. A reserved word cannot be used as an identifier.
- 3. C's data types enable the compiler to determine how to store a particular value in memory and what operations can be performed on that value. Three standard data types are int, double, and char. The data type of each variable must be declared.
- 4. The executable statements are derived from the algorithm and are translated into machine language. Assignment statements are used to perform computations and store results in memory. Function calls are used to get data (function scanf) and to display values stored in memory (function printf).

## NEW C CONSTRUCTS

| Construct | Effect |
| :--- | :--- |
| #include directive<br>#include <stdio.h> | Tells the preprocessor to give the program access to the header file for standard I/O library. This includes information about the printf and scanf functions. |
| #define directive for naming constant macros<br>#define PI 3.14159<br>#define STAR '*' | Tells the preprocessor to use 3.14159 as the definition of the name PI and '*' as the meaning of the identifier STAR. |
| main function heading<br>int main(void) | Marks the start of the function where program execution begins. |
| variable declaration<br>double pct, wt;<br>int high, mid, low; | Allocates memory cells named pct and wt for storage of double-precision real numbers, cells named high, mid, and low for storage of integers. |
| assignment statement<br>distance = speed * time; | Stores the product of speed and time as the value of the variable distance. |
| calls to input functions<br>scanf("%lf%d", &pct, &high); | Copies input data from the keyboard into the type double variable pct and the type int variable high. |
| calls to output functions<br>printf("Percentage is %.3f\n", pct); | Displays a line with the string "Percentage is" followed by the value of pct rounded to three decimal places. |
| return statement<br>return (0); | Final statement of function main. |

## Quick-Check Exercises

- 1. What value is assigned to the type integer variable p by the statement
   p = 3200.0 / 4.0 - 10.0 + 120.0;

- 2. What value is assigned to p by the following statement, assuming p is 93.5?
   p = p / 0.5;

- 3. Show the exact form of the output line displayed when p is 9.
   printf("Four values of p are %2d*%3d*%4d*%d\n",
      p, p, p, p);

- 4. Show the exact form of the output line displayed when p is 12.7092.
   printf("Four values of p are %3.1f*%5.1f*%6.2f*%f\n",
    p, p, p, p);

- 5. What data types would you use to represent the following items: number of children at school, a letter grade on an exam, the average number of school days a child is absent each year?

- 6. In which step of the software development method are the problem inputs and outputs identified?

- 7. If function scanf is getting two numbers from the same line of input, what characters should be used to separate them?

- 8. How does the computer determine how many data values to get from the input device when a scanf operation is performed?

- 9. In an interactive program, how does the program user know how many data values to enter when the scanf function is called?

- 10. Does the compiler flag syntax or run-time errors?

## Answers to Quick-Check Exercises

- 1. 910
- 2. 187.0
- 3. Four values of p are 9*9*9*9*9*9 (1 = blank)
- 4. Four values of p are 12.7*12.7*12.71*12.709200
- 5. int, char, double
- 6. analysis
- 7. blanks
- 8. It depends on the number of placeholders in the format string.
- 9. from reading the prompt
- 10. syntax errors

## Review Questions

- 1. What type of information should be specified in the block comment at the very beginning of the program?
- 2. Which variables below are syntactically incorrect?
  - MAX
  - _mid
  - __double
  - var@
  - peta
  - hash#
  - old avg
  - #num

- 3. What is the output of the following program fragment?
   ```c
   #include <stdio.h>
   int main (void)
   {
      int p, l;
      p = 0;
      l = 5;
      p = 4 * l;
      l++;
      printf("Value of p = %d\n", p);
      return (0);
   }
   ```

- 4. Stylistically, which of the following identifiers would be good choices for names of constant macros?
   gravity G MAX_SPEED Sphere_Size

- 5. Write the data requirements, necessary formulas, and algorithm for Programming Project 9 in the next section.

- 6. The average pH of citrus fruits is 2.2, and this value has been stored in the variable avg_citrus_pH. Provide a statement to display this information in a readable way.

- 7. List three standard data types of C.

- 8. Convert the program statements below to take input data and echo it in batch mode.
   printf("Enter two characters> ");
   scanf("%c%c", &c1, &c2);
   printf("Enter three integers separated by spaces> ");
   scanf("%d%d%d", &n, &m, &p);

- 9. Write an algorithm that finds the area of a rectangle, stores the result in the variable called area, and displays it.

## Programming Projects

- 1. Write a program that calculates taxi fare at a rate of $1.50 per mile. Your program should interact with the user in this manner:
   TAXI FARE CALCULATOR
   Enter beginning odometer reading>> 78602.5
   Enter ending odometer reading>> 78622.7
   You traveled a distance of 20.2 miles. At $1.50 per mile,
   your fare is $30.30.

- 2. Write a program to assist in the design of a hydroelectric dam. Prompt the user for the height of the dam and for the number of cubic meters of water that are projected to flow from the top to the bottom of the dam each second. Predict how many megawatts (1MW = 10^6 W) of power will be produced if 90% of the work done on the water by gravity is converted to electrical energy. Note that the mass of one cubic meter of water is 1000 kg. Use 9.80 m/sec^2 as the gravitational constant g. Be sure to use meaningful names for both the gravitational constant and the 90% efficiency constant. For one run, use a height of 170 m and flow of 1.30 x 10^3 m^3/s. The relevant formula (w = work, m = mass, g = gravity, and h = height) is: w = mgh.

- 3. Write a program that estimates the temperature in a freezer (in °C) given the elapsed time (hours) since a power failure. Assume this temperature (T) is given by
  
  T = 4t^2 / (t + 2) - 20
  
  where t is the time since the power failure. Your program should prompt the user to enter how long it has been since the start of the power failure in whole hours and minutes. Note that you will need to convert the elapsed time into hours and minutes. For example, if the user entered 2 30 (2 hours 30 minutes), you would need to convert this to 2.5 hours.

- 4. Write a program to convert a sum of money in US dollars to British pounds.

## DATA REQUIREMENTS

### Problem Input

```
float dollar /* currency in US dollars */
```

### Problem Output

```
float pound /* currency in British pounds */
```

### Relevant Formula

1 USD = 0.65 GBP

- 5. Hospitals use programmable pumps to deliver medications and fluids to intravenous lines at a set number of milliliters per hour. Write a program to output information for the labels the hospital pharmacy places on bags of I.V. medications indicating the volume of medication to be infused and the rate at which the pump should be set. The program should prompt the user to enter the quantity of fluid in the bag and the number of minutes over which it should be infused. Output the VTBI (volume to be infused) in ml and the infusion rate in ml/hr.
