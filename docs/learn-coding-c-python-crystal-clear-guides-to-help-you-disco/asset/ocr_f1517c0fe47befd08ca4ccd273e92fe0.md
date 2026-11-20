# Variables

Variables differ slightly when using C++ as opposed to Python. In Python, you can simply state that ‘a’ equals 10 and a variable is assigned. However, in C++ a variable has to be declared with its type before it can be used.

# THE DECLARATION OF VARIABLES

You can declare a C++ variable by using statements within the code. There are several distinct types of variables you can declare. Here’s how it works.

**STEP 1** Open up a new, blank C++ file and enter the usual code headers:

```cpp
#include <iostream>
using namespace std;
int main()
{
}
```

![](bbox=[0.06, 0.48, 0.48, 0.65])

**STEP 3** You can build and run the code but it won't do much, other than store the values 10 and 5 to the integers a and b. To output the contents of the variables, add:

```cpp
cout << a;
cout << "\n";
cout << b;
```

The cout << "\n"; part simply places a new line between the output of 10 and 5.

![](bbox=[0.68, 0.41, 0.93, 0.65])

**STEP 2** Start simple by creating two variables, a and b, with one having a value of 10 and the other 5. You can use the data type int to declare these variables. Within the curly brackets, enter:

```cpp
int a;
int b;
a = 10;
b = 5;
```

![](bbox=[0.19, 0.73, 0.48, 0.95])

**STEP 4** Naturally you can declare a new variable, call it result and output some simple arithmetic:

```cpp
int result;
result = a + b;
cout << result;
```

Insert the above into the code as per the screenshot.

![](bbox=[0.5, 0.78, 0.93, 0.95])