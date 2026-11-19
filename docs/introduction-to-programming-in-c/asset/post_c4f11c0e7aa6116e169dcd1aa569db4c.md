
## Appendix B
## Designing Elementary Programs

As stated in Chapter 0, “Introduction—Invitation to the Text,” this book is intended for the introductory student who wishes to learn computer programming in the C++ language. The text of the book is filled with elementary example programs, and others that are not so elementary. The intention of these programs is to show the user how the various syntactical features of the language should be used. However, as I have indicated from time to time, there is considerable latitude regarding the selection of C++ syntax to be used for the solutions of various programmable problems. The initial purpose of this appendix is to discuss the nature of this latitude. However, more importantly, this latitude is bounded by a realm of programming things that should not be done, i.e., inferior programming practice. Accordingly, the real purpose of this appendix is to discuss this boundary between what C++ programming things should not be done, as distinct from what things should be done in programming.

There are two levels at which this discussion occurs. The first is at the level of elementary programming, in which classes are not explicitly considered. The other level considers the problems explicitly related to programming with the class syntax.

### B.1 Things to Be Aware of in Elementary C++ Programming

In general, a computer program is an organized sequence of instructions that tells a computer how to perform specific processing. The processing commonly reflects a problem that has been encountered in the user’s environment, for which the user requires a resolution. The program is written in a computer language, and the computer uses another program, such as a compiler to translate the program from its original language, i.e., C++, into machine language. These observations about computer languages, compilers and machine language are beyond the scope of this book and of this appendix. However, the question of how to design and organize a program using a computer programming language is the entire focus of this book.

Once we understand the formalisms of a computer language, we find that a computer program shares its properties with any other set of instructions that tell the user how to perform a specific task. Specifically, every program is broken up into a series of functions, in which one function, typically main, calls other functions, which also may call other functions. When a C++ program contains one or more class definitions, the methods of the class are invoked on behalf of the objects of the class in much the same way that functions of a program are called. The result is that the functions and methods of a C++ program share the same general organization.

In general, this organization is similar to that of most sets of instructions, typically having three main parts. The first is the beginning or initialization, consisting of a sequence of activities that begin the execution of the function or method by establishing initial values, either by explicit initializations or by accessing passed parameters. The second part is the main processing, which may be executed iteratively in a loop or may be executed as straight-line processing. This is typically the main task that a function or method is intended to perform. In general, a well-written function or method should execute only one main task, making calls as appropriate to subtasks. In the third place is the termination of the function or method, which generally involves returning a value to the caller and in some cases, storing values that may be accessed for additional purposes later in the program's execution.

As mentioned above, it is important to design and develop each function or method so that it has only one main purpose. If an operation has a direct connection to the main purpose of a function, it should be developed within the code of that function. However, if it is a subtheme, it should be relegated to a called function or method. There is nothing quite as confusing and distracting as seeing a large chunk of secondary code stuck in the middle of a top-level function.

### B.1.1 Designing Some Elementary Calls and Functions

Perhaps the simplest example of this kind of problem is found in programs that do temperature conversions. Usually the problem statement asks for a program that accepts an input temperature in Fahrenheit and is asked to have the result output in Celsius.

Usually, the beginning programmer incorporates the formula directly into the code of the main function. However, it is much neater to produce a separate function that does the conversion and returns the result to the calling program, as shown below.

```
#include <iostream>
using namespace std;
double convertFtoC ( double ); // prototype declaration
main() {
double tempF;
cout << "Enter a Fahrenheit Temperature: ";
cin >> tempF;
if (!cin.eof() && cin.good() && tempF > -453.2 )
    cout << "Celsius Temperature = "
        << convertFtoC( tempF ) << endl;
else if ( !cin.eof() )
    cout << "Invalid temperature entered." << endl;
    return 0;
}
double convertFtoC ( double x )
{ return (x - 32 ) * 5 / 9; }
```

In addition to being neater programming, the convertFtoC function can be placed into our own function library, to be called by other programs as needed.

Another important problem is whether or not to include terminal inputs (cin>>) in a function or method. Using the rule above, they may be included in a function if the main intent of the function is to accept and validate terminal inputs. However, if the function has some other main purpose, its sole inputs should be through its parameters.

In the program above, the usage of the terminal input ( cin>> ) is problematic because the associated testing makes that part of the main function code very busy. Terminal inputs are the most error-prone parts of programming because the programmer has no control over what the user might enter in response to a program prompt. Consequently, the function that does terminal input should not seek to return a user data value to the calling function via the return statement. The appropriate thing to return via the return statement is a status value which the calling program can test. The status value can be passed back to the calling program by using a parameter that provides a reference or pointer to a variable in the calling function. This is shown below in the reworked programmed example of temperature conversion. (Note that using the exit function in the acceptTerminalInputTemp function requires the inclusion of the library cstdlib.)

```
#include <iostream>
using namespace std;
#include <cstdlib>

int acceptTerminalInputTemp ( double* );
double convertFtoC ( double ); // prototype declarations

int main () { double tempF;
cout << "Enter a Fahrenheit Temperature: ";
if ( ( acceptTerminalInputTemp ( &tempF ) )
cout << "Celsius Temperature = "
<< convertFtoC ( tempF ) << endl;

else
cout << "Invalid temperature entered." << endl;
return 0;
}

double acceptTerminalInputTemp ( double* x ) {
int status = 1; // assume valid input
double tempF;
cin >> tempF;
if ( cin.eof() )
exit (1); // terminate immediately if user entered control-z

if ( cin.good() && & tempF > -453.2 )
x = tempF;
else
{ cout << "Input value invalid or out of range" << endl;
status = 0; // return status for incorrect input
return status;
}
}

double convertFtoC ( double x )
{ return ( x - 32 ) * 5 / 9; }
```

### B.1.2 Importance of the Order of Executing Test Conditions

Another thing that is very important is the order in which tests are done. The rule is that the most important test should be done first. Both examples in the section above illustrate this rule with regard to the testing of the terminal input. In both cases, there are three conditions tested in the following order: (1) cin.eof(), (2) cin.good(), and (3) tempF > -453.2. The test for cin.eof() is done first because it determines whether or not to terminate the program input immediately. Next, if the user has not terminated the program input, the next test is for cin.good(), i.e., for whether the user has entered a data value that conforms to the field specification of the named variable (in this case, the variable tempF). The two programs above choose to terminate if the user has entered invalid data, but other applications may wish to continue until the user has entered either EOF (i.e., Control-Z) or valid data. The third test, tempF > -453.2, compares the input data value with the acceptable range of values allowed for this application. In all cases, a similar order should be developed for all ordered tests or compound conditionals such as these. Otherwise the program will experience strange side effects. For instance, if cin.good() is tested before cin.eof() the user will not be able to enter EOF (Control-Z) to terminate the program. Also, if the variable tempF contains invalid data (i.e., non-numeric data), executing the condition tempF > -453.2 first will cause the program to fail when invalid data has been entered.

### B.1.3 To Use or Not To Use Arrays

Many times, a new programmer will look at the mass of data to be entered into a program that he is about to write and will make the assumption that all of the data has to be entered into the program before calculations can commence. This is often not true, though, because the programmer has not examined the task from the point of view of how it would be processed by a computer as opposed to how it would be accomplished by a human. We will take as an example a very simple exercise, such as “Write a C++ program that will accept a series of double-precision numbers from the user’s terminal
