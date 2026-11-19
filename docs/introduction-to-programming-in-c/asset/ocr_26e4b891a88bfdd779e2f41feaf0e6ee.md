one main task, making calls as appropriate to subtasks. In the third place is the termination of the function or method, which generally involves returning a value to the caller and in some cases, storing values that may be accessed for additional purposes later in the program's execution.

As mentioned above, it is important to design and develop each function or method so that it has only one main purpose. If an operation has a direct connection to the main purpose of a function, it should be developed within the code of that function. However, if it is a subtheme, it should be relegated to a called function or method. There is nothing quite as confusing and distracting as seeing a large chunk of secondary code stuck in the middle of a top-level function.

# B.1.1 Designing Some Elementary Calls and Functions

Perhaps the simplest example of this kind of problem is found in programs that do temperature conversions. Usually the problem statement asks for a program that accepts an input temperature in Fahrenheit and asked to have the result output in Celsius.

Usually, the beginning programmer incorporates the formula directly into the code of the main function. However, it is much neater to produce a separate function that does the conversion and returns the result to the calling program, as shown below.

```
#include <iostream>
using namespace std;
double convertFtoC ( double ); // prototype declaration
main() {
double tempF;
cout << "Enter a Fahrenheit Temperature: ";
cin >> tempF;
```