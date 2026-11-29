
4.

```cpp
#include <iostream>
using namespace std;
int main()
{
    int myArray[10];
    cout << "Enter 10 integers, press [ENTER] "
         << "after every integer.\n";
    for (int i = 0; i < 10; i++)
    {
        cin >> myArray[i];
    }
    for (int j = 0; j < 10; j++)
    {
        cout << myArray[j] << endl;
    }
    return 0;
}
```

## 13.4 Further Reading

- http://www.cplusplus.com/doc/tutorial/arrays/
- http://www.cplusplus.com/forum/beginner/43663/
- http://msdn.microsoft.com/en-us/library/7wkxxx2e.aspx
- https://www.youtube.com/watch?v=SFGOAKYXiDo

## Chapter 14

## Blocks, Functions, and Scope

### 14.1 Blocks

Since we've covered **if** statements and loops, let's go into more detail about the code that's contained within them. When you need to contain multiple lines of code, we've shown how to use braces. These braces will create a new layer in the code, and the lines within would be grouped into what is known as a compound statement, sometimes called a block.

Take a look at the example below. There are two blocks here: the one where **x** is less than 5, and one where **x** is greater than 5. Notice the variables declared in each, **y** and **z**. When these are declared, they are only usable within the blocks that they were declared. When that block reaches its end, they are lost to the rest of the program. This is because the scope of the variables within the blocks is limited to those blocks. We discuss scope further at the end of this chapter.

```cpp
int x;
cin >> x;
if (x < 5)
{
    int y;       // Declares y
    cin >> y;    // User input stored in y
    x += y;      // Sets x to x + y
}
else if (x > 5)
{
    int z;        // Declares z
    cin >> z;     // User input stored in z
    x -= z;       // Sets x to x - z
}
cout << x;
```

### 14.2 Basic Functions in C++

### 14.2.1 What are functions and why do we use them?

Functions are an important part of C++ programming. Without them, programs would be confusing and difficult to troubleshoot. When programs are written, they tend to be written in logical chunks which we call subprograms. These subprograms are known as functions in C++ which, when called in a program, may execute whatever the programmer wants. Simply put, functions are like miniature programs that when pieced together form the actual program that you are trying to write.

### 14.2.2 The parts of a basic function

A function declaration (sometimes known as the prototype) is normally placed before the main() function in your code. This lets the compiler know that there is a function that will be defined in more detail further on in your program. With basic functions, your declarations should start with a return type such as double, int, and so on; this is the data type your function will return.

After the return type, the next item that needs to be written is the function’s name, which can be almost anything you want. Remember that you will be using it again later in your code, so it makes sense to make it something short and logical that you can remember! Now that you have your data type and your function name, it’s time for zero or more function parameters. These will be written inside parentheses immediately following your function’s name. Each parameter is in turn made up of a data type and a name like a variable declaration. A comma separates function parameters and your declaration must end with a semicolon after the closing right parenthesis. Here is an example of a function declaration:

![](img/2ce6f85dcc7178c5bc64eefc344b248b_94_0.png)

Figure 14.1: The structure of a function declaration

```cpp
//cost and price are parameters
double profit (int cost, double price);
```

Using a function looks much like an abbreviated version of the function declaration. A function call is responsible for telling the compiler when and how to execute a function. Function calls are found in another function like main(). Often the user is prompted to enter necessary data with cout statements and his or her response is collected with cin. Once this data is collected, the program holds it until a function call is made somewhere in the code. Once the function call is made, the compiler takes the entered data and then uses the code in the function definition (which we will go over shortly) to operate on the parameters and return a value. For your function call, write your function name followed by the variables or values you want to pass in. In a function call, it is not necessary to specify the data types, as they are already understood.

Here is an example of a function call:

```cpp
#include <iostream>
using namespace std;

// function declaration (prototype)
double profit (int cost, double price);

int main ()
{
    double a, b;
    int c;
    cout << "Enter the manufacturing cost of the item: ";
    cin >> c;
    cout << "Enter the retail price of the item: ";
    cin >> b;

    // function call to profit with cost = c and price = b
    a = profit (c, b);
    cout << a << endl;
    return 0;
}
```

You have a declaration and a function call now. The only thing left is the code inside the function definition—the **function body** is the most important part because it contains the code needed by the compiler to execute the function.

The function definition will usually have a lot more code than both the declaration and the function call. As a result, the definition and body are also more difficult to write than the declaration or call. The function definition and body is often placed after your `main()` function. Multiple function definitions and bodies can be placed after your `main()` in no particular order, though it makes it less confusing if you use the same order as when they were declared. Start your function definition with your **function heading**, which looks exactly like your function declaration but without a semicolon. Following your heading, you need your function body. Start your function body by placing an opening left brace (`{`) on the line following your heading. The code that makes up the function body follows the brace. After the code in the body is finished, you end the body with a closing right brace (`}`). Notice that the semicolon is not necessary either after your heading or after your closing brace. The standard rules for semicolons apply within the body of the function, though. What goes inside the function body depends completely on what you want the function to do. You may declare variables to be used just in your function and can leave the function using `return` statements at any time.

Below is an example of a function definition:

```cpp
// function definition
double profit (int cost, double price)
{
    double p; // temporary variable
    p = price - cost; // calculate the profit
    return p; // return the result to the calling function
}
```

Great, now that you have a grasp of the three major parts of basic functions we can move on to other related material!

The functions we just described are known as **programmer-defined functions** since the programmer defines these functions. There are also **predefined functions** which are available for your convenience. Predefined functions are functions that are already written and defined. In order to use predefined functions, the programmer needs to include the necessary library and then call the function wherever they need it.

In the following example we will use the sqrt() function to calculate the square root of the user's input. The sqrt() function is described in more detail in Chapter 17.

```cpp
#include <iostream>
#include <cmath>
using namespace std;
int main()
{
    double num;
    cout << "Please enter a number: ";
    cin >> num;
    cout << sqrt(num) << endl;
    return 0;
}
```

### 14.3 void Functions

**void functions** are functions that do not return a value. Notice that other function declarations that do return a value start with their return type such as double, int, or the like. void functions behave the same except no value is returned. A common application where a void function is used is printing the result of calculations to the screen. The calculations might be performed elsewhere, but the results would be printed using the void function. Syntax for void functions works in the same way as normal functions, but the keyword void is written where the
