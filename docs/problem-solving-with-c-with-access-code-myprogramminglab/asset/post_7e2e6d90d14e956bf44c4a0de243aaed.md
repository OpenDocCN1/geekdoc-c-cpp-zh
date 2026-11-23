
## DISPLAY 2.16 Comments and Named Constants

```cpp
//File Name: health.cpp (Your system may require some suffix other than cpp.)
//Author: Your Name Goes Here.
//Email Address: you@yourmachine.bla.bla
//Assignment Number: 2
//Description: Program to determine if the user is ill.
//Last Changed: September 23, 2006

#include <iostream>
using namespace std;

int main()
{
    const double NORMAL = 98.6; //degrees Fahrenheit
    double temperature;

    cout << "Enter your temperature: ";
    cin >> temperature;

    if (temperature > NORMAL)
    {
        cout << "You have a fever.\n";
        cout << "Drink lots of liquids and get to bed.\n";
    }
    else
    {
        cout << "You don't have a fever.\n";
        cout << "Go study.\n";
    }

    return 0;
}
```

## Sample Dialogue

```
Enter your temperature: 98.6
You don't have a fever.
Go study.
```

## Naming Constants

There are two problems with numbers in a computer program. The first is that they carry no mnemonic value. For example, when the number 10 is encountered in a program, it gives no hint of its significance. If the program is a banking program, it might be the number of branch offices or the number of teller windows at the main office. In order to understand the program, you need to know the significance of each constant. The second problem is that when a program needs to have some numbers changed, the changing tends to introduce errors. Suppose that 10 occurs twelve times in a banking program, that four of the times it represents the number of branch offices, and that eight of the times it represents the number of teller windows at the main office. When the bank opens a new branch and the program needs to be updated, there is a good chance that some of the 10s that should be changed to 11 will not be, or some that should not be changed will be. The way to avoid these problems is to name each number and use the name instead of the number within your program. For example, a banking program might have two constants with the names BRANCH_COUNT and WINDOW_COUNT. Both these numbers might have a value of 10, but when the bank opens a new branch, all you need do in order to update the program is to change the definition of BRANCH_COUNT.

How do you name a number in a C++ program? One way is to initialize a variable to that number value, as in the following example:

```
int BRANCH_COUNT = 10;
int WINDOW_COUNT = 10;
```

There is, however, one problem with this method of naming number constants: You might inadvertently change the value of one of these variables. C++ provides a way of marking an initialized variable so that it cannot be changed. If your program tries to change one of these variables, it produces an error condition. To mark a variable declaration so that the value of the variable cannot be changed, precede the declaration with the word const (which is an abbreviation of constant). For example:

```
const int BRANCH_COUNT = 10;
const int WINDOW_COUNT = 10;
```

If the variables are of the same type, it is possible to combine the previous lines into one declaration, as follows:

```
const int BRANCH_COUNT = 10, WINDOW_COUNT = 10;
```

However, most programmers find that placing each name definition on a separate line is clearer. The word const is often called a modifier, because it modifies (restricts) the variables being declared.

A variable declared using the const modifier is often called a declared constant. Writing declared constants in all uppercase letters is not required by the C++ language, but it is standard practice across C++ programmers.

Once a number has been named in this way, the name can then be used anywhere the number is allowed, and it will have exactly the same meaning as the number it names. To change a named constant, you need change only the initializing value in the const variable declaration. The meaning of all occurrences of BRANCH_COUNT, for instance, can be changed from 10 to 11 simply by changing the initializing value of 10 in the declaration of BRANCH_COUNT.

Although unnamed numeric constants are allowed in a program, you should seldom use them. It often makes sense to use unnamed number constants for well-known, easily recognizable, and unchangeable quantities, such as 100 for the number of centimeters in a meter. However, all other numeric constants should be given names in the fashion we just described. This will make your programs easier to read and easier to change. Display 2.16 contains a simple program that illustrates the use of the declaration modifier const.

## Naming Constants with the const Modifier

When you initialize a variable inside a declaration, you can mark the variable so that the program is not allowed to change its value. To do this, place the word const in front of the declaration, as described below:

### SYNTAX

```
const Type_Name Variable_Name = Constant;
```

### EXAMPLES

```
const int MAX_TRIES = 3;
const double PI = 3.14159;
```

## SELF-TEST EXERCISES

- 35. The following if-else statement will compile and run without any problems. However, it is not laid out in a way that is consistent with the other if-else statements we have used in our programs. Rewrite it so that the layout (indenting and line breaks) matches the style we used in this chapter.

  ```
  if (x < 0) {
      x = 7;
      cout << "x is now positive.";
  } else {
      x = -7;
      cout << "x is now negative.";
  }
  ```

- 36. What output would be produced by the following two lines (when embedded in a complete and correct program)?

  ```
  //cout << "Hello from";
  cout << "Self-Test Exercise";
  ```

- 37. Write a complete C++ program that asks the user for a number of gallons and then outputs the equivalent number of liters. There are 3.78533 liters in a gallon. Use a declared constant. Since this is just an exercise, you need not have any comments in your program.

## CHAPTER SUMMARY

- Use meaningful names for variables.
- Be sure to check that variables are declared to be of the correct data type.
- Be sure that variables are initialized before the program attempts to use their value. This can be done when the variable is declared or with an assignment statement before the variable is first used.
- Use enough parentheses in arithmetic expressions to make the order of operations clear.
- Always include a prompt line in a program whenever the user is expected to enter data from the keyboard, and always echo the user's input.
- An `if-else` statement allows your program to choose one of two alternative actions. An `if` statement allows your program to decide whether to perform some one particular action.
- A `do-while` loop always executes its loop body at least once. In some situations, a `while` loop might not execute the body of the loop at all.
- Almost all number constants in a program should be given meaningful names that can be used in place of the numbers. This can be done by using the modifier `const` in a variable declaration.
- Use an indenting, spacing, and line-break pattern similar to the sample programs.
- Insert comments to explain major subsections or any unclear part of a program.

## Answers to Self-Test Exercises

- 1. `int feet = 0, inches = 0;`
   `int feet(0), inches(0);`
- 2. `int count = 0;`
   `double distance = 1.5;`
   Alternatively, you could use
   `int count(0);`
   `double distance(1.5);`
- 3. `sum = n1 + n2;`
- 4. `length = length + 8.3;`
- 5. `product = product * n;`

- 6. The actual output from a program such as this is dependent on the system and the history of the use of the system.

  ```
  #include <iostream>
  using namespace std;
  int main()
  {
      int first, second, third, fourth, fifth;
      cout << first << " " << second << " " << third
           << " " << fourth << " " << fifth << endl;
      return 0;
  }
  ```

- 7. There is no unique right answer for this one. Below are possible answers:

  - a. speed
  - b. pay_rate
  - c. highest or max_score

  ```
  cout << "The answer to the question of\n"
       << "Life, the Universe, and Everything is 42.\n";
  ```

  ```
  cout << "Enter a whole number and press return: ";
  cin >> the_number;
  ```

  ```
  cout.setf(ios::fixed);
  cout.setf(ios::showpoint);
  cout.precision(3);
  ```

  ```
  #include <iostream>
  using namespace std;
  int main()
  {
      cout << "Hello world\n";
      return 0;
  }
  ```

  ```
  #include <iostream>
  using namespace std;
  int main()
  {
      int n1, n2, sum;
      cout << "Enter two whole numbers\n";
      cin >> n1 >> n2;
      sum = n1 + n2;
      cout << "The sum of " << n1 << " and "
           << n2 << " is " << sum << endl;
      return 0;
  }
  ```
