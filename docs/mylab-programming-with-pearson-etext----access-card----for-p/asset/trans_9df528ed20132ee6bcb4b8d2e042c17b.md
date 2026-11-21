

## 编程示例 转换温度

The program in Display 5.2 takes a Fahrenheit temperature as input and outputs the equivalent Celsius temperature. A Fahrenheit temperature F can be converted to an equivalent Celsius temperature C as follows:

C = (5/9)(F - 32)

The function celsius shown in Display 5.2 uses this formula to do the temperature conversion.

## return Statements in void Functions

Both void functions and functions that return a value can have return statements. In the case of a function that returns a value, the return statement specifies the value returned. In the case of a void function, the return statement simply ends the function call. As we saw in the previous chapter, every function that returns a value must end by executing a return statement. However, a void function need not contain a return statement. If it does not contain a return statement, it will end after executing the code in the function body. It is as if there were an implicit return statement just before the final closing brace } at the end of the function body. For example, the functions initialize_screen and show_results in Display 5.2 would perform exactly the same if we omitted the return statements from their function definitions.

### void functions and return statements

The fact that there is an implicit return statement before the final closing brace in a function body does not mean that you never need a return statement in a void function. For example, the function definition in Display 5.3 might be used as part of a restaurant management program. That function outputs instructions for dividing a given amount of ice cream among the people at a table. If there are no people at the table (that is, if number equals 0), then the return statement within the if statement terminates the function call and avoids a division by zero. If number is not 0, then the function call ends when the last cout statement is executed at the end of the function body.

By now you may have guessed that the main part of a program is actually the definition of a function called main. When the program is run, the function main is automatically called and it, in turn, may call other functions. Although it may seem that the return statement in the main part of a program should be optional, officially it is not. Technically, the main part of a program is a function that returns a value of type int, so it requires a return statement. However, the function main is used as if it were a void function. Treating the main part of your program as a function that returns an integer may sound

The main part of a program is a function

## DISPLAY 5.2 void Functions (part 1 of 2)

```cpp
//Program to convert a Fahrenheit temperature to a Celsius temperature.
#include <iostream>

void initialize_screen();
//Separates current output from
//the output of the previously run program.

double celsius(double fahrenheit);
//Converts a Fahrenheit temperature
//to a Celsius temperature.

void show_results(double f_degrees, double c_degrees);
//Displays output. Assumes that c_degrees
//is equivalent to f_degrees Fahrenheit.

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

//Definition uses iostream:
void initialize_screen( )
{
    using namespace std;
    cout << endl;
    return; //This return is optional
}

double celsius(double fahrenheit)
{
    return ((5.0/9.0)*(fahrenheit - 32));
}

//Definition uses iostream:
void show_results(double f_degrees, double c_degrees)
{
```

## DISPLAY 5.2 void Functions (part 2 of 2)

```cpp
47 using namespace std;
48 cout.setf(ios::fixed);
49 cout.setf(ios::showpoint);
50 cout.precision(1);
51 cout << f_degrees
52 << " degrees Fahrenheit is equivalent to\n"
53 << c_degrees << " degrees Celsius.\n";
54 return; // This return is optional.
55 }
```

### Sample Dialogue

I will convert a Fahrenheit temperature to Celsius.
Enter a temperature in Fahrenheit: 32.5
32.5 degrees Fahrenheit is equivalent to
0.3 degrees Celsius.

## DISPLAY 5.3 Use of return in a void Function

### Function Declaration

```cpp
1 void ice_cream_division(int number, double total_weight);
2 //Outputs instructions for dividing total_weight ounces of
3 //ice cream among number customers.
4 //If number is 0, nothing is done.
```

### Function Definition

```cpp
1 //Definition uses iostream:
2 void ice_cream_division(int number, double total_weight)
3 {
4 using namespace std;
5 double portion;
6 if (number == 0)
7 return; // If number is 0, then the
8 // function execution ends here.
9 portion = total_weight/number;
10 cout.setf(ios::fixed);
11 cout.setf(ios::showpoint);
12 cout.precision(2);
13 cout << "Each receives "
14 << portion << " ounces of ice cream." << endl;
15 }
```

crazy, but that's the tradition. It might be best to continue to think of the main part of the program as just “the main part of the program” and not worry about this minor detail.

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

- 3. Suppose you omitted the return statement in the function definition for initialize_screen in Display 5.2. What effect would it have on the program? Would the program compile? Would it run? Would the program behave any differently? What about the return statement in the function definition for show_results in that same program? What effect would it have on the program if you omitted the return statement in the definition of show_results? What about the return statement in the function definition for celsius in that same program? What effect would it have on the program if you omitted the return statement in the definition of celsius?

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

