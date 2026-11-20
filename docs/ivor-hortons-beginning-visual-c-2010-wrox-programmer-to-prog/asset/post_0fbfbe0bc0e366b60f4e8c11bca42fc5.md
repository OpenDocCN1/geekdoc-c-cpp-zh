
## TRY IT OUT Using lambda expressions

This example shows the use of a variety of lambda expressions:

![](img/cd2ccde59e96c04ece6f9813fb59cffa_772_0.png)

```
// Ex10_14.cpp Using lambda expressions
#include <algorithm>
#include <iostream>
#include <iomanip>
#include <iterator>
#include <ctime>
#include <cstdlib>
using namespace std; // Just to avoid a lot of using directives in the example...

// Template function to return the average of the elements in a vector
template <class T> T average(const vector<T>& vec)
{
   T sum(0);
   for_each(vec.begin(), vec.end(),
            [&sum](const T& value){ sum += value; });
   return sum/vec.size();
}

// Template function to set a vector to values beginning with start
// and incremented by increment
template <class T> void setValues(vector<T>& vec, T start, T increment)
{
   T current(start);
   generate(vec.begin(), vec.end(), [&current]() {
      T result = current;
      current += increment;
      return result;
   });
}

// Template function to set a vector to random values between min and max
template <class T> void randomValues(vector<T>& vec, T min, T max)
{
   srand(static_cast<unsigned int>(time(0))); // Initialize random
   generate(vec.begin(), vec.end(),
            [&](){ return static_cast<T>(static_cast<double>(rand())/
            RAND_MAX*(max-min)+min)); });
}

// Template function to list the values in a vector
template <class T> void listVector(const vector<T>& vec)
{
   int count = 0; // Used to control outputs per line
   for_each(vec.begin(), vec.end(),
            [&count](const T& n)->void { cout << setw(10) << n;
               if(++count % 5)
                  cout << " ";
               else
                  cout << endl; });
}

int main()
{
    vector<int> integerData(50);
    randomValues(integerData, 1, 10); // Set random integer values
    cout << "Vector contains:" << endl;
    listVector(integerData);
    cout << "Average value is " << average(integerData) << endl;

    vector<double> realData(20);
    setValues(realData, 5.0, 2.5); // Set real values starting at 5.0
    cout << "Vector contains:" << endl;
    listVector(realData);
    cout << "Average value is " << average(realData) << endl;

    return 0;
}
```

code snippet Ex10_14.cpp

This example produces output similar to the following:

```
Vector contains:
  1   7   7   6   6
  6   1   5   7   1
  2   9   5   5   1
  6   7   3   2   1
  1   8   7   7   9
  3   9   9   6   3
  9   4   2   3   5
  5   1   2   5   5
  3   2   7   3   7
  6   3   5   2   3
Average value is 4
Vector contains:
  5    7.5   10   12.5   15
 17.5  20   22.5   25   27.5
  30  32.5   35   37.5   40
 42.5  45   47.5   50   52.5
Average value is 28.75
```

Where the example uses random number generation, the values are likely to be different.

## How It Works

There are four function templates that use lambda expressions in the implementation of the functions that operate on vector containers. The first template function in sequence, average(), calculates the average value of the elements in a vector by passing the following lambda expression as the last argument to the STL for_each() function:

```
[&sum](const T& value){ sum += value; }
```

The sum variable that is declared in the average() function is accessed by reference in the lambda to accumulate the sum of all the elements. The parameter to the lambda is value, which is of type reference to T, so the lambda automatically deals with whatever type of element is stored in the vector.

The next function template is setValues(). This sets the elements of a vector in sequence with the first element set to start, the next to start+increment, the next to start+2*increment, and so on. Thus, the function will set the vector elements to any set of equispaced values. The function calls the STL generate() function that is defined in the algorithm header. This function sets a sequence of elements, defined by the first two iterator arguments, to the value returned by the function object you specify as the third argument. In this case, the third argument is the lambda expression:

```
[increment, &current]() -> T {
   T result = current;
   current += increment;
   return result;
}
```

The lambda accepts no arguments, but it accesses increment by value and current by reference, the latter being used to store the next value to be set. The following lambda expression is exactly the same as the one above:

```
[=]() mutable -> T {
   T result = current;
   current += increment;
   return result;
}
```

The third function template is randomValues(), which stores random values of the appropriate type in the elements of a vector. The values will be in the range from min to max, the second and third arguments to the function.

The first statement in the function is:

```
srand(static_cast<unsigned int>(time(0))); // Initialize random number generator
```

This calls the srand() function that is defined in the cstdlib header. This function initializes the sequence of random numbers generated by the rand() function, also defined in the cstdlib header. The argument to srand() is an unsigned integer value that is the seed for the random number generator. The same seed will always produce the same sequence of random numbers, so here the argument is the current time that is returned by the time() function (defined in the ctime header). This will always return a different integer each time it is called, so the sequence of random numbers will be different each time the randomValues() function is called.

The randomValues() function calls the generate() function to store values produced by the following lambda expression in the vector:

```
[=]() { return static_cast<T>(static_cast<double>(rand())/
RAND_MAX*(max-min)+min); }
```

All variables within scope are accessible by value, and this includes the randomValues() function parameters, min and max. The RAND_MAX constant represents the maximum integer that the rand() function can return, so the expression for the value to be returned evaluates to a value in the range min to max.

The last template function is listVector(), which outputs the values of the elements in a vector with five values on each line. It uses the following lambda expression as the argument to the for_each() function to do this:

```
[&count](const T& n)->void { cout << setw(10) << n; if(++count % 5) cout << " "; else cout << endl; }
```

The capture clause in the expression captures the variable count that is defined in the listVector() function by reference, and this variable is used to record the count of the number of values processed. The parameter is of type const reference to T, so any element type can be processed. The body of the lambda outputs the value of the current element, n, and the if statement ensures that after every fifth value, a newline is written to cout. The setw() manipulator ensures values are presented in the output in a field that is 10 characters wide, so we get nice neat columns of output.

In main(), you first create a vector that can store 50 integers, and then call randomValues() to set the elements to random values between one and 10:

```
vector<int> integerData(50);
randomValues(integerData, 1, 10); // Set random integer values
cout << "Vector contains:" << endl;
listVector(integerData);
cout << "Average value is " << average(integerData) << endl;
```

The call to listVector() outputs the values, five to a line, as you see in the output that was produced. The last statement above calls the average() template function to calculate the average of the values in the vector. In all three template functions, the type is deduced from the vector<int> argument that is passed, and this also determines the type in the lambda expression that each function uses.

The next block of code in main() is:

```
vector<double> realData(20);
setValues(realData, 5.0, 2.5); // Set real values starting at 5.0
cout << "Vector contains:" << endl;
listVector(realData);
cout << "Average value is " << average(realData) << endl;
```

This uses a vector storing values of type double, and its elements' values are set using the setValues() template. The output shows that everything works as expected.

## Wrapping a Lambda Expression

An extension to the STL functional header defines the function<> class template that you can use to define a wrapper for a function object; this includes a lambda expression. The function<> template is referred to as a polymorphic function wrapper because an instance of the template can wrap a variety of function objects with a given parameter list and return type. I won't discuss all the details of the function<> class template, but I'll just show how you can use it to wrap a lambda expression. Using the function<> template to wrap a lambda expression effectively gives a name to the lambda expression, which not only provides the possibility of recursion within a lambda expression, it also allows you to use the lambda expression in multiple statements or pass
