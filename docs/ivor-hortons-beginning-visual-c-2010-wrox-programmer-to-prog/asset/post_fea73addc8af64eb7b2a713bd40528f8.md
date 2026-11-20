
## Use of the const Modifier

You can apply the const modifier to a parameter to a function to tell the compiler that you don't intend to modify it in any way. This causes the compiler to check that your code indeed does not modify the argument, and there are no error messages when you use a constant argument.

## TRY IT OUT Passing a const

You can modify the previous program to show how the const modifier changes the situation.

```cpp
// Ex5_08.cpp
// Using a reference to modify caller arguments

#include <iostream>
using std::cout;
using std::endl;

int incr10(const int& num);   // Function prototype

int main(void)
{
   const int num(3);   // Declared const to test for temporary creation
   int value(6);

   int result = incr10(num);
   cout << endl << "incr10(num) = " << result
        << endl << "num = " << num;

   result = incr10(value);
   cout << endl << "incr10(value) = " << result;
   cout << endl << "value = " << value;

   cout << endl;
   return 0;
}

// Function to increment a variable by 10
int incr10(const int& num)   // Function with const reference argument
{
   cout << endl << "Value received = " << num;
   // num += 10;   // this statement would now be illegal
   return num+10;   // Return the incremented value
}
```

The output when you execute this is:

```
Value received = 3
incr10(num) = 13
num = 3
Value received = 6
incr10(value) = 16
value = 6
```

## How It Works

You declare the variable num in main() as const to show that when the parameter to the function incr10() is declared as const, you no longer get a compiler message when passing a const object.

It has also been necessary to comment out the statement that increments num in the function incr10(). If you uncomment this line, you'll find the program no longer compiles, because the compiler won't allow num to appear on the left side of an assignment. When you specified num as const in the function header and prototype, you promised not to modify it, so the compiler checks that you kept your word.

Everything works as before, except that the variables in main() are no longer changed in the function.

By using lvalue reference parameters, you now have the best of both worlds. On one hand, you can write a function that can access caller arguments directly and avoid the copying that is implicit in the pass-by-value mechanism. On the other hand, where you don't intend to modify an argument, you can get all the protection against accidental modification you need by using a const modifier with an lvalue reference type.

## Rvalue Reference Parameters

I'll now illustrate briefly how parameters that are rvalue reference types differ from parameters that are lvalue reference types. Keep in mind that this won't be how rvalue references are intended to be used. You'll learn about that later in the book. Let's look at an example that is similar to Ex5_07.cpp.

## TRY IT OUT Using rvalue Reference Parameters

Here's the code for this example:

![](img/cd2ccde59e96c04ece6f9813fb59cffa_312_0.png)

```cpp
// Ex5_09.cpp
// Using an rvalue reference parameter
#include <iostream>
using std::cout;
using std::endl;

int incr10(int& num); // Function prototype

int main(void)
{
   int num(3);
   int value(6);
   int result(0);

   result = incr10(num); // Increment num
   cout << endl << "incr10(num) = " << result
        << endl << "num = " << num;

   result = incr10(value); // Increment value
   cout << endl << "incr10(value) = " << result
        << endl << "value = " << value;

   result = incr10(value+num);      // Increment an expression
   cout << endl << "incr10(value+num) = " << result
        << endl << "value = " << value;
   result = incr10(5);              // Increment a literal
   cout << endl << "incr10(5) = " << result
        << endl << "5 = " << 5;
   cout << endl;
   return 0;
}
// Function to increment a variable by 10   // Function with rvalue reference argument
int incr10(int& num)
{
   cout << endl << "Value received = " << num;
   num += 10;
   return num;       // Return the incremented value
}
code snippet Ex5_09.cpp
```

Compiling and executing this produces the output:

```
Value received = 9
incr10(value+num) = 19
value = 6
Value received = 5
incr10(5) = 15
5 = 5
```

## How It Works

The incr10() function now has an rvalue reference parameter type. In main(), you call the function with the expression value+num as the argument. The output shows that the function returns the value of the expression incremented by 10. Of course, you saw earlier that if you try to pass an expression as the argument for an lvalue reference parameter, the compiler will not allow it.

Next, you pass the literal, 5, as the argument, and again, the value returned shows the incrementing works. The output also shows that the literal 5 has not been changed, but why not? The argument in this case is an expression consisting of just the literal 5. The expression has the value 5 when it is evaluated, and this is stored in a temporary location that is referenced by the function parameter.

If you uncomment the statements at the beginning of main(), the code will not compile. A function that has an rvalue reference parameter can only be called with an argument that is an rvalue. Because sum and value are lvalues, the compiler flags the statements that pass these as arguments to incr10() as errors.

While this example shows that you can pass an expression as the argument corresponding to an rvalue reference, and that within the function, the temporary location holding the value of the expression can be accessed and changed, this serves no purpose in this context. You will see when we get to look into defining classes that in some circumstances, rvalue reference parameters offer significant advantages.

> An important point to keep in mind is that even though an rvalue reference parameter may refer to an rvalue — the result of an expression that is temporary — the rvalue reference parameter itself is not an rvalue, it is an lvalue. There are circumstances where you will want to convert the rvalue reference parameter from an lvalue to an rvalue. You will see in Chapter 8 how this can arise and how you can use the std::move() library function to convert an lvalue to an rvalue.

## Arguments to main()

You can define main() with no parameters (or better, with the parameter list as void), or you can specify a parameter list that allows the main() function to obtain values from the command line from the execute command for the program. Values passed from the command line as arguments to main() are always interpreted as strings. If you want to get data into main() from the command line, you must define it like this:

```cpp
int main(int argc, char *argv[])
{
    // Code for main()...
}
```

The first parameter is the count of the number of strings found on the command line, including the program name, and the second parameter is an array that contains pointers to these strings plus an additional element that is null. Thus, argc is always at least 1, because you at least must enter the name of the program. The number of arguments received depends on what you enter on the command line to execute the program. For example, suppose that you execute the DoThat program with the command:

```
DoThat.exe
```

There is just the name of the .exe file for the program, so argc is 1 and the argv array contains two elements — argv[0] pointing to the string "DoThat.exe", and argv[1] that contains null.

Suppose you enter this on the command line:

```
DoThat or else "my friend" 999.9
```

Now argc is 5 and argv contains six elements, the last element being 0 and the first five pointing to the strings:

```
"DoThat" "or" "else" "my friend" "999.9"
```

You can see from this that if you want to have a string that includes spaces received as a single string, you must enclose it between double quotes. You can also see that numerical values are read as strings, so if you want conversion to the numerical value, that is up to you.

Let's see it working.

## TRY IT OUT Receiving Command-Line Arguments

This program just lists the arguments it receives from the command line.

![](img/cd2ccde59e96c04ece6f9813fb59cffa_315_0.png)

```cpp
// Ex5_10.cpp
// Reading command line arguments
#include <iostream>
using std::cout;
using std::endl;

int main(int argc, char* argv[])
{
   cout << endl << "argc = " << argc << endl;
   cout << "Command line arguments received are: " << endl;
   for(int i = 0 ; i < argc ; i++)
      cout << "argument " << (i+1) << ": " << argv[i] << endl;

   return 0;
}
```

code snippet Ex5_10.cpp

You have two choices when entering the command-line arguments. After you build the example in the IDE, you can open a command window at the folder containing the .exe file, and then enter the program name followed by the command-line arguments. Alternatively, you can specify the command-line arguments in the IDE before you execute the program. Just open the project properties window by selecting Project > Properties from the main menu and then extend the Configuration Properties tree in the left pane by clicking the plus sign (+). Click the Debugging folder and enter the items to be passed to the application as values for the Command Arguments property.

I enter the following in the command window with the current directory containing the .exe file for the program:

```
Ex5_10 trying multiple "argument values" 4.5 0.0
```

Here is the output from resulting from my input:

```
argc = 6
Command line arguments received are:
argument 1: Ex5_10
argument 2: trying
argument 3: multiple
argument 4: argument values
argument 5: 4.5
argument 6: 0.0
```
