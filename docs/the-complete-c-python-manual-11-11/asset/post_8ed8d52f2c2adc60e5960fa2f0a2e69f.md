
## Do... While Loop

A do... while loop differs slightly from that of a for or even a while loop. Both for and while set and examine the state of the condition at the start of the loop, or the top of the loop if you prefer. However, a do... while loop, is similar to a while loop but instead checks the condition at the bottom of the loop.

### DO LOOPS

The good thing about a do... while loop is that it's guaranteed to run through at least once. It's structure is: do, followed by statements, while condition is true. This is how it works.

### STEP 1

Begin with a new, blank C++ file and enter the standard headers:

```cpp
#include <iostream>
using namespace std;

int main ()
{

}
```

![](img/140ffc487d82ceeb0aea36a604da7885_129_0.png)

### STEP 2

Begin with a simple number count:

```cpp
int num = 1;

do
{
    cout << "Number: " << num << endl;
    num = num + 1;
}
while (num < 30 );

return 0;
```

![](img/140ffc487d82ceeb0aea36a604da7885_129_1.png)

### STEP 3

Now, here's a look at the structure of a do... while loop. First you create an integer called num, with the value of 1. Now the do... while loops begins. The code inside the body of the loop is executed at least once, then the condition is checked for either true or false.

```cpp
// Create integer with the value of 1
int num = 1;

do // Do... While loop Begins
{
    cout << "Number: " << num << endl; // Display the current value of num
    num = num + 1; // Adds 1 to the value of num
}
while (num < 30 ); // Tests the condition of num (true or false)
```

### STEP 4

If the condition is true, the loop is executed. This condition has been expressed as false, the loop terminates and the code continues. This means you can create a loop where the code continues until the user enters a certain character.

![](img/140ffc487d82ceeb0aea36a604da7885_129_2.png)

### STEP 5

If you want code to add up user inputted numbers until the user enters zero:

```cpp
{
    float number, sum = 0.0;
    cout << "****** Program to execute a Do...
    While loop continuously ****** << endl;
    cout << "\nEnter 0 to stop and display the
    sum of all the numbers entered\n" << endl;
    cout << "^_^";
    cout << "\n" << endl;
    do
    cout << "\nPlease enter a number: ";
    cin >> number;
    sum += number;
    } while (number != 0.0);
    cout << "Total sum of all numbers: " << sum;
    return 0;
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_130_0.png)

### STEP 6

The code from Step 5 works as follows: two floating point variables are assigned, number and sum, both with the value of 0.0. There is a brief set of instructions for the user, then the do... while loop begins.

```cpp
}
First number, sum = 0.0
cout << "****** Program to execute a Do...
While loop continuously ****** << endl;
cout << "\nEnter 0 to stop and display the
sum of all the numbers entered\n" << endl;
cout << "^_^";
cout << "\n" << endl;
```

### STEP 7

The do... while loop in this instance asks the user to input a number, which you assigned to the float variable, number. The calculation step uses the second floating point variable, sum, which adds the value of number every time the user enters a new value.

```cpp
do {
cout << "\nPlease enter a number: ";
cin >> number;
sum += number;
```

### STEP 8

Finally, the while statement checks the condition zero, then the loop is terminated. If the user has entered indefinitely. When the user finally enters zero, the value of sum, the total value of all the user’s input, is displayed. The loop, and the program, then ends.

![](img/140ffc487d82ceeb0aea36a604da7885_130_1.png)

### STEP 9

Using the countdown and Blast Off! code used previously, a do... while loop would look like:

```cpp
{
    int a = 10;
    do
    {
    cout << a << endl;
    a = a - 1;
    } while ( a != 0);
    cout << "\nBlast Off!" << endl;
    return 0;
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_130_2.png)

### STEP 10

The main advantage of using a do... while loop is because it’s an exit-condition loop; whereas a while loop is an entry-control loop. Therefore, if your code requires a loop that needs to be executed at least once (for example, to check the number of lives in a game), then a do... while loop is perfect.

![](img/140ffc487d82ceeb0aea36a604da7885_130_3.png)

## If Statement

The decision making statement ‘if’ is probably one of the most used statements in any programming language, regardless of whether it’s C++, Python, BASIC or anything else. It represents a junction in the code, where IF one condition is true, do this; or IF it’s false, do that.

### IF ONLY

If uses a Boolean expression within its statement. If the Boolean expression is true, the code within the statement is executed. If not, then the code after the statement is executed instead.

### STEP 1

First, create a new C++ file and enter the relevant standard headers, as usual:

```cpp
#include <iostream>
using namespace std;
int main ()
{
}
```

### STEP 2

If is best explained when you use a number-based condition:

```cpp
int num = 1;
if ( num < 30 )
{
    cout << "The number is less than 30." << endl;
}
cout << "Value of number is: " << num << endl;
return 0;
}
```

### STEP 3

What’s going on here? To begin, an integer called num was created and assigned with the value of 1. The if statement comes next, and in this case we’ve instructed code that if the condition, the value, of num is less than 30, then the code within the braces should be executed.

### STEP 4

The second cout statement displays the current value of num and the program terminates safely. It’s easy to see how the if statement works if you were to change the initial value of num from 1 to 31.

```cpp
#include <iostream>
using namespace std;
int main ()
{
    int num = 31; // Change the value of num
    if ( num < 30 ) // If value of num is 1
    {
```

### STEP 5

When you change the value to anything above 30, then build and run the code, you can see that the only line to be outputted to the screen is the second cout statement, displaying the current value of num. This is because the initial if statement is false, so it ignores the code within the braces.

![](img/140ffc487d82ceeb0aea36a604da7885_132_0.png)

### STEP 6

You can include an if statement within a do... while loop, for example:

```cpp
{   float temp;
    do
    {
        cout << "\nEnter the temperature (or
-10000 to exit): " << endl;
        cin >> temp;
        if (temp < 0 )
        {
            cout << "\nBrrrr, it's really cold!"
        << endl;
        }
        if (temp > 0 )
        {
            cout << "\nAt least it's not
freezing!" << endl;
        }
    } while ( temp != -10000 );
    cout << "\nGood bye\n" << endl;
    return 0;
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_132_1.png)

### STEP 7

The code in Step 6 is simplistic but effective. First we have a do... while loop that asks the user to enter the current temperature.

![](img/140ffc487d82ceeb0aea36a604da7885_132_2.png)

### STEP 8

The first statement checks to see if the user's inputted value is less than or equal to zero. If it is, then the output is Brrrr, it's really cold! Otherwise, if the input is greater than zero, the code outputs 'At least it's not freezing!'.

![](img/140ffc487d82ceeb0aea36a604da7885_132_3.png)

### STEP 9

Finally, if the user enters the value -10000, which is the do... while loop is terminated and a friendly 'Good bye' is displayed to the screen.

![](img/140ffc487d82ceeb0aea36a604da7885_132_4.png)

### STEP 10

Using if is quite powerful, if it's used correctly. Just remember that if the condition is true then the code executes what's in the braces. If not, it continues on its merry way. See what else you can come up with using if and a combination of loops.

![](img/140ffc487d82ceeb0aea36a604da7885_132_5.png)

## If... Else Statement

There is a much better way to use an if statement in your code, with if... else if... else works in much the same way as a standard if statement. If the Boolean expression is true, the code within the braces is executed. Else, the code within the next set of braces is used instead.

### IF YES, ELSE NO

There are two sections of code that can be executed depending on the outcome in an if... else statement. It's quite easy to visualise once you get used to its structure.

### STEP 1

Begin with a new C++ file and the standard headers:

```cpp
#include <iostream>
using namespace std;
int main ()
{
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_133_0.png)

### STEP 2

Let's expand the code from the If Statement on the previous page:

```cpp
{
int num = 1;
if ( num < 30 )
cout << "The number is less than 30!" <<
endl;
else
cout << "The number is greater than 30!"
<< endl;
}
return 0;
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_133_1.png)

### STEP 3

The first line in the code creates the integer called num and gives it a value of 1. The if statement checks to see if the value of num is less than thirty and if it is outputs 'The number is less than 30' to the console.

```cpp
if ( num < 30 )
{
    cout << "The number is less than 30!" << endl;
}
```

### STEP 4

The else companion to if checks if the number is greater than 30 and if so, then displays 'The number is greater than 30!' to the console; and finally, the code is terminated satisfactorily.

```cpp
else
{
    cout << "The number is greater than 30!" << endl;
}
```

### STEP 5

You can change the value of num in the code or you can improve the code by asking the user to enter a value:

```cpp
{
int num;
cout << "Enter a number: ";
cin >> num;
if ( num < 30 )
{
    cout << "The number is less than 30!" <<
    endl;
}
else
{
    cout << "The number is greater than 30!"
    << endl;
}
return 0;
}
```
