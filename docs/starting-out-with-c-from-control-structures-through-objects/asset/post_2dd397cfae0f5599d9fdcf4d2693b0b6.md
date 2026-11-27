
34. A program contains the following function.

```
int cube(int num)
{
   return num * num * num;
}
```

Write a statement that passes the value 4 to this function and assigns its return value to the variable result.

35. Write a function named timesTen that accepts an argument. When the function is called, it should display the product of its argument multiplied times 10.

36. A program contains the following function.

```
void display(int arg1, double arg2, char arg3)
{
   cout << "Here are the values: "
        << arg1 << " " << arg2 << " "
        << arg3 << endl;
}
```

Write a statement that calls the procedure and passes the following variables to it:

```
int age;
double income;
char initial;
```

37. Write a function named getNumber that uses a reference parameter variable to accept an integer argument. The function should prompt the user to enter a number in the range of 1 through 100. The input should be validated and stored in the parameter variable.

## True or False

- 38. T F Functions should be given names that reflect their purpose.
- 39. T F Function headers are terminated with a semicolon.
- 40. T F Function prototypes are terminated with a semicolon.
- 41. T F If other functions are defined before main, the program still starts executing at function main.
- 42. T F When a function terminates, it always branches back to main, regardless of where it was called from.
- 43. T F Arguments are passed to the function parameters in the order they appear in the function call.
- 44. T F The scope of a parameter is limited to the function which uses it.
- 45. T F Changes to a function parameter always affect the original argument as well.
- 46. T F In a function prototype, the names of the parameter variables may be left out.
- 47. T F Many functions may have local variables with the same name.
- 48. T F Overuse of global variables can lead to problems.
- 49. T F Static local variables are not destroyed when a function returns.
- 50. T F All static local variables are initialized to -1 by default.

## Find the Errors

Each of the following functions has errors. Locate as many errors as you can.

```
56. void total(int value1, value2, value3)
{
    return value1 + value2 + value3;
}
```

```
57. double average(int value1, int value2, int value3)
{
    double average;
    average = value1 + value2 + value3 / 3;
}
```

```
58. void area(int length = 30, int width)
{
    return length * width;
}
```

```
59. void getValue(int value&)
{
    cout << "Enter a value: ";
    cin >> value;
}
```

```
60. (Overloaded functions)
int getValue()
{
    int inputValue;
    cout << "Enter an integer: ";
    cin >> inputValue;
    return inputValue;
}
double getValue()
{
    double inputValue;
    cout << "Enter a floating-point number: ";
    cin >> inputValue;
    return inputValue;
}
```

## Programming Challenges

Visit www.myprogramminglab.com to complete many of these Programming Challenges online and get instant feedback.

### 1. Markup

Write a program that asks the user to enter an item's wholesale cost and its markup percentage. It should then display the item's retail price. For example:

- If an item's wholesale cost is 5.00 and its markup percentage is 100%, then the item's retail price is 10.00.
- If an item's wholesale cost is 5.00 and its markup percentage is 50%, then the item's retail price is 7.50.

![](img/cb50af9c16179642c9b2f83307a76847_396_0.png)

The program should have a function named calculateRetail that receives the wholesale cost and the markup percentage as arguments, and returns the retail price of the item.

Input Validation: Do not accept negative values for either the wholesale cost of the item or the markup percentage.

### 2. Rectangle Area—Complete the Program

If you have downloaded this book's source code from the companion Web site, you will find a partially written program named areaRectangle.cpp in the Chapter 06 folder. (The companion Web site is at www.pearsonhighered.com/gaddis.) Your job is to complete the program. When it is complete, the program will ask the user to enter the width and length of a rectangle, and then display the rectangle's area. The program calls the following functions, which have not been written:

- getLength – This function should ask the user to enter the rectangle's length, and then return that value as a double.
- getWidth – This function should ask the user to enter the rectangle's width, and then return that value as a double.
- getArea – This function should accept the rectangle's length and width as arguments, and return the rectangle's area. The area is calculated by multiplying the length by the width.
- displayData – This function should accept the rectangle's length, width, and area as arguments, and display them in an appropriate message on the screen.

### 3. Winning Division

Write a program that determines which of a company's four divisions (Northeast, Southeast, Northwest, and Southwest) had the greatest sales for a quarter. It should include the following two functions, which are called by main.

- double getSales() is passed the name of a division. It asks the user for a division's quarterly sales figure, validates the input, then returns it. It should be called once for each division.
- void findHighest() is passed the four sales totals. It determines which is the largest and prints the name of the high grossing division, along with its sales figure.

Input Validation: Do not accept dollar amounts less than $0.00.

### 4. Safest Driving Area

Write a program that determines which of five geographic regions within a major city (north, south, east, west, and central) had the fewest reported automobile accidents last year. It should have the following two functions, which are called by main.

- int getNumAccidents() is passed the name of a region. It asks the user for the number of automobile accidents reported in that region during the last year, validates the input, then returns it. It should be called once for each city region.
- void findLowest() is passed the five accident totals. It determines which is the smallest and prints the name of the region, along with its accident figure.

Input Validation: Do not accept an accident number that is less than 0.

### 5. Falling Distance

When an object is falling because of gravity, the following formula can be used to determine the distance the object falls in a specific time period:

```
d = 1/2 gt^2
```

The variables in the formula are as follows: d is the distance in meters, g is 9.8, and t is the amount of time, in seconds, that the object has been falling.

Write a function named fallingDistance that accepts an object's falling time (in seconds) as an argument. The function should return the distance, in meters, that the object has fallen during that time interval. Write a program that demonstrates the function by calling it in a loop that passes the values 1 through 10 as arguments, and displays the return value.

### 6. Kinetic Energy

In physics, an object that is in motion is said to have kinetic energy. The following formula can be used to determine a moving object's kinetic energy:

```
KE = 1/2 mv^2
```

The variables in the formula are as follows: KE is the kinetic energy, m is the object's mass in kilograms, and v is the object's velocity, in meters per second.

Write a function named kineticEnergy that accepts an object's mass (in kilograms) and velocity (in meters per second) as arguments. The function should return the amount of kinetic energy that the object has. Demonstrate the function by calling it in a program that asks the user to enter values for mass and velocity.

### 7. Celsius Temperature Table

The formula for converting a temperature from Fahrenheit to Celsius is

```
C = 5/9(F - 32)
```

where F is the Fahrenheit temperature and C is the Celsius temperature. Write a function named celsius that accepts a Fahrenheit temperature as an argument. The function should return the temperature, converted to Celsius. Demonstrate the function by calling it in a loop that displays a table of the Fahrenheit temperatures 0 through 20 and their Celsius equivalents.
