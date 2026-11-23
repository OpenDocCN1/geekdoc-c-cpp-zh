
## DISPLAY 5.2 void Functions (part 1 of 2)

```cpp
// Program to convert a Fahrenheit temperature to a Celsius temperature.
#include <iostream>

void initialize_screen( );
// Separates current output from
// the output of the previously run program.

double celsius(double fahrenheit);
// Converts a Fahrenheit temperature
// to a Celsius temperature.

void show_results(double f_degrees, double c_degrees);
// Displays output. Assumes that c_degrees
// Celsius is equivalent to f_degrees Fahrenheit.

int main( )
{
    using namespace std;
    double f_temperature, c_temperature;

    initialize_screen( );
    cout << "I will convert a Fahrenheit temperature"
         << " to Celsius.\n"
         << "Enter a temperature in Fahrenheit: ";
    cin >> f_temperature;

    c_temperature = celsius(f_temperature);

    show_results(f_temperature, c_temperature);
    return 0;
}

// Definition uses iostream:
void initialize_screen( )
{
    using namespace std;
    cout << endl;
    return; // This return is optional.
}

double celsius(double fahrenheit)
{
    return ((5.0/9.0)*(fahrenheit - 32));
}

// Definition uses iostream:
void show_results(double f_degrees, double c_degrees)
```

## DISPLAY 5.2 void Functions (part 2 of 2)

```cpp
using namespace std;
cout.setf(ios::fixed);
cout.setf(ios::showpoint);
cout.precision(1);
cout << f_degrees
     << " degrees Fahrenheit is equivalent to\n"
     << c_degrees << " degrees Celsius.\n";
return;  // This return is optional.
```

### Sample Dialogue

I will convert a Fahrenheit temperature to Celsius.
Enter a temperature in Fahrenheit: 32.5
32.5 degrees Fahrenheit is equivalent to
0.3 degrees Celsius.

## DISPLAY 5.3 Use of return in a void Function

### Function Declaration

```cpp
void ice_cream_division(int number, double total_weight);
// Outputs instructions for dividing total_weight ounces of
// ice cream among number customers.
// If number is 0, nothing is done.
```

### Function Definition

```cpp
// Definition uses iostream:
void ice_cream_division(int number, double total_weight)
{
    using namespace std;
    double portion;
    if (number == 0)
        return;  // If number is 0, then the
                 // function execution ends here.
    portion = total_weight/number;
    cout.setf(ios::fixed);
    cout.setf(ios::showpoint);
    cout.precision(2);
    cout << "Each one receives "
         << portion << " ounces of ice cream." << endl;
}
```

## SELF-TEST EXERCISES

- 1. What is the output of the following program?

```cpp
#include <iostream>
void friendly();
void shy(int audience_count);
int main()
{
    using namespace std;
    friendly();
    shy(6);
    cout << "One more time.\n";
    shy(2);
    friendly();
    cout << "End of program.\n";
    return 0;
}

void friendly()
{
    using namespace std;
    cout << "Hello\n";
}

void shy(int audience_count)
{
    using namespace std;
    if (audience_count < 5)
        return;
    cout << "Goodbye\n";
}
```

- 2. Are you required to have a return statement in a void function definition?

- 3. Suppose you omitted the return statement in the function definition for initialize_screen in Display 5.2. What effect would it have on the program? Would the program compile? Would it run? Would the program behave any differently? What about the return statement in the function

1 The C++ Standard says that you can omit the return 0 in the main part, but many compilers still require it.

definition for show_results in that same program? What effect would it have on the program if you omitted the return statement in the definition of show_results? What about the return statement in the function definition for celsius in that same program? What effect would it have on the program if you omitted the return statement in the definition of celsius?

- 4. Write a definition for a void function that has three arguments of type int and that outputs to the screen the product of these three arguments. Put the definition in a complete program that reads in three numbers and then calls this function.

- 5. Does your compiler allow void main() and int main()? What warnings are issued if you have int main() and do not supply a return 0; statement? To find out, write several small test programs and perhaps ask your instructor or a local guru.

- 6. Is a call to a void function used as a statement or is it used as an expression?

## 5.2 CALL-BY-REFERENCE PARAMETERS

When a function is called, its arguments are substituted for the formal parameters in the function definition, or to state it less formally, the arguments are “plugged in” for the formal parameters. There are different mechanisms used for this substitution process. The mechanism we used in Chapter 4, and thus far in this chapter, is known as the call-by-value mechanism. The second main mechanism for substituting arguments is known as the call-by-reference mechanism.

### A First View of Call-by-Reference

The call-by-value mechanism that we used until now is not sufficient for certain subtasks. For example, one common subtask is to obtain one or more input values from the user. Look back at the program in Display 5.2. Its tasks are divided into four subtasks: initialize the screen, obtain the Fahrenheit temperature, compute the corresponding Celsius temperature, and output the results. Three of these four subtasks are implemented as the functions initialize_screen, celsius, and show_results. However, the subtask of obtaining the input is implemented as the following four lines of code (rather than as a function call):

```cpp
cout << "I will convert a Fahrenheit temperature"
     << " to Celsius.\n"
     << "Enter a temperature in Fahrenheit: ";
cin >> f_temperature;
```

The subtask of obtaining the input should be accomplished by a function call. To do this with a function call, we will use a call-by-reference parameter.

A function for obtaining input should set the values of one or more variables to values typed in at the keyboard, so the function call should have one or more variables as arguments and should change the values of these argument variables. With the call-by-value formal parameters that we have used until now, an argument in a function call can be a variable, but the function takes only the value of the variable and does not change the variable in any way. With a call-by-value formal parameter only the value of the argument is substituted for the formal parameter. For an input function, we want the variable (not the value of the variable) to be substituted for the formal parameter. The call-by-reference mechanism works just in this way. With a call-by-reference formal parameter (also called simply a reference parameter), the corresponding argument in a function call must be a variable and this argument variable is substituted for the formal parameter. It is as if the argument variable were literally copied into the body of the function definition in place of the formal parameter. After the argument is substituted in, the code in the function body is executed and this code can change the value of the argument variable.

A call-by-reference parameter must be marked in some way so that the compiler will know it from a call-by-value parameter. The way that you indicate a call-by-reference parameter is to attach the ampersand sign, &, to the end of a type name in the formal parameter list in both the function declaration and the header of the function definition. For example, the following function definition has one formal parameter, f_variable, and that formal parameter is a call-by-reference parameter:

```cpp
void get_input(double& f_variable)
{
    using namespace std;
    cout << "I will convert a Fahrenheit temperature"
         << " to Celsius.\n"
         << "Enter a temperature in Fahrenheit: ";
    cin >> f_variable;
}
```

In a program that contains this function definition, the following function call sets the variable f_temperature equal to a value read from the keyboard:

```cpp
get_input(f_temperature);
```

Using this function definition, we could easily rewrite the program shown in Display 5.2 so that the subtask of reading the input is accomplished by this function call. However, rather than rewrite an old program, let's look at a completely new program.

Display 5.4 demonstrates call-by-reference parameters. The program doesn't do very much. It just reads in two numbers and writes the same numbers out, but in the reverse order. The parameters in the functions get_numbers and swap_values call-by-reference parameters. The input is performed by the function call

```cpp
get_numbers(first_num, second_num);
```
