
Notice that switching the order of these two statements doesn't affect the end outcome of this program. We could have switched these two statements in the original program and still gotten the correct outcome. This highlights the concept that the order of some sets of statements is critically important while the order of other sets of statements is not. In particular, these two statements are not dependent on each other, whereas the third statement (`feet_in_mile = yards_in_mile*feet_in_yard;`) is dependent on the other two.

The output produced by the last line in this scenario is:

Mile = 315 Feet.

Generally, as it can be seen by this example, it is a good practice to initialize variables (when their initial value is known). The reason is that before you initialize a variable, any random value could be stored in it. By initializing the variable, you know definitively what the variable will evaluate to at any point in your program.

In the original version of this program, we first declared our variables and then initialized them. As shown in the `feet_in_mile` example, these two steps can be done at once. Thus the lines from the original program:

```
int feet_in_mile, yards_in_mile;
int feet_in_yard;
yards_in_mile = 1760;
feet_in_yard = 3;
```

can be replaced by

```
int feet_in_mile, yards_in_mile=1760;
int feet_in_yard=3;
```

If this replacement is done, it's less likely that the programmer will make the error illustrated in this example.

## 6.5 Use of constants

### How to Define a Constant

The term variable infers the ability to change. However, most would agree that the number of feet in a yard is not changing any time soon. In fact, this quantity is truly a constant, one that doesn't change. In order to make code more readable, and to prevent the value of a constant changing during the program, C provides for a facility to define constants through the preprocessor directive, #define. Here is how we would use the directive to define both the number of feet in a yard and the number of yards in a mile:

```
#define YARDS_IN_MILE 1760
#define FEET_IN_YARD 3
```

### How #define Works

Literally, what #define does is a search and replace of every occurrence of the constant name with the constant value that follows it, before sending the program to the compiler. You never get to visually see the program with these replaced values, but this is indeed what the compiler receives. As a side note, a common error beginning programmers make in defining constants is adding a semicolon where there should not be one:

```
#define YARDS_IN_MILE 1760;
#define FEET_IN_YARD 3;
```

In many situations, this little additional character can prevent a program from compiling. Imagine the expression

```
YARDS_IN_MILE*FEET_IN_YARD
```

Utilizing the incorrect defines above, this would translate to

```
1760;*3;
```

which is not syntactically correct.

You will also notice that the constant identifier names are all uppercase. While this is not required, it is a standard convention that most programmers follow. If you follow this convention, then it's easy to see which identifiers refer to variables and which refer to constants as you look through a long program.

### Why to Use Constants

Here is a list of reasons to use constants in a program, instead of either just a literal value, like 3, or storing the value in a variable:

- 1) It is easier to ascertain the meaning of FEET_IN_YARD than 3, since 3 could possibly refer to many different conceptual ideas.
- 2) You can guarantee that the value of the constant will NOT change during the course of the entire program, whereas a variable may, if the programmer isn't careful.
- 3) If, for some reason, a constant does change in between program executions, you can change the value of it in a single location at the top of the program. An example of this situation is writing a checkers program with a 8x8 board size, and then wanting to see what the game would look like with a 10x10 board.

In C99, the keyword const can also be used to declare a constant. The syntax is slightly different since it contains a type for the constant, an equal sign for assignment, and a semicolon. Here is an example:

`const double PI = 3.14159;`

## 6.6 Reading input from the user: scanf

### How to Use scanf

We have now discussed how to print out formatted information to the screen, but this isn't nearly as useful unless we can read in information from the user. Once we can get input from the user, the programs we write can react to the user's specific information, instead of always doing the exact same thing.

When you read in information from the keyboard, you MUST read it into a variable. In particular, you must read it into the address of the variable. (This is where the variable is stored in memory.)

In order to do this, you must specify the type of information being read, and the name of the variable into which you want the information read. For example, the following line would read in an integer into the variable number (assuming it is already declared as an int):

```
scanf( "%d", &number);
```

The & in front of number means "address of." This simply says to store whatever the user enters into the memory address where number is stored. Leaving out the & will cause your program to crash, most likely!!!

You may also read in multiple pieces of information at once. The following line reads in the month and day of birth into the integer variables month and day, assuming they are already declared.

```
scanf( "%d%d", &month, &day);
```

When the user enters this information, they must separate what they enter with a space. Let's use the added feature of being able to read in information from the user to edit our second program:

### Second Program Edited

```
// Arup Guha
// My Second C Program, edited
// 9/2/03
// Computes the number of feet user ran.
```

```c
#include <stdio.h>

#define YARDS_IN_MILE	1760
#define FEET_IN_YARD	3

int main(void) {
    // Initialize necessary variables.
    int feet_in_mile, num_miles;
    feet_in_mile = YARDS_IN_MILE*FEET_IN_YARD;

    // Prompt for and read in the user input.
    printf("How many miles did you run?\n");
    scanf("%d", &num_miles);

    // Calculate and print out the miles ran.
    printf("You ran %d feet.\n",
           feet_in_mile*num_miles);

    return 0;
}
```

This program runs and works as before computing the variable feet_in_mile. The picture after this second line of code looks like:

![](img/bbbd8c71a6bd5bba7787e429c04163d6_157_0.png)

Thus, num_miles is currently uninitialized.

Now, the user will be prompted with a message to enter the number of miles they ran.

The scanf statement will WAIT until the user enters some information and hits enter. After this is done, the value entered by the user will be stored in the variable num_miles.

Note: If the user doesn't enter the proper type of information, then the behavior of the scanf may not be as intended. A good exercise would be to try running a program that is expecting an integer input and actually enter a floating point number or a string and see what happens.

Let's say that the user entered 3, now our picture looks like:

![](img/bbbd8c71a6bd5bba7787e429c04163d6_157_1.png)

In the final printf statement, an integer is printed out. Note that even though we don't have a variable to store the total number of feet the user ran, we can STILL display that information to the screen, since we're allowed to print out the value of any expression.

The final output for this run of the program will be:

You ran 15840 feet.

## 6.7 Output Formatting Issues

### Effect of Incorrect Percent Codes for Output

Now, consider the program below that prints out the value of multiple expressions in a single printf statement. (Note: time is a double, rate is an int, and rate*time is a double.)

```
// Arup Guha
// 2/15/2010
// Calculates the total distance the user ran.
#include <stdio.h>

int main(void) {
    // Declare necessary variables.
    int rate;
    double time;

    // Prompt for and read in the user input.
    printf("How fast(mph) did you run?\n");
    scanf("%d", &rate);
    printf("How many hours did you run?\n");
    scanf("%lf", &time);

    // Print out the distance ran.
    printf("You ran %lf hours at %d mph for %lf miles.\n",
           time, rate, rate*time);

    return 0;
}
```

If you use the wrong code, the output is unpredictable!!! Also, if the order of the codes is incorrect, the output is unpredictable.
