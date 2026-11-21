
- n) A function that calls itself either directly or indirectly (i.e., through another function) is a(n) _______ function.
- o) A recursive function typically has two components—one that provides a means for the recursion to terminate by testing for a(n) _______ case and one that expresses the problem as a recursive call for a slightly simpler problem than the original call.
- p) It is possible to have various functions with the same name that operate on different types or numbers of arguments. This is called function _______.
- q) The _______ enables access to a global variable with the same name as a variable in the current scope.
- r) The _______ qualifier is used to declare read-only variables.
- s) A function _______ enables a single function to be defined to perform a task on many different data types.

## 6.2

For the program in Fig. 6.33, state the scope (either function scope, global namespace scope, block scope or function-prototype scope) of each of the following elements:

- a) The variable x in main.
- b) The variable y in cube.
- c) The function cube.
- d) The function main.
- e) The function prototype for cube.
- f) The identifier y in the function prototype for cube.

```cpp
1 // Exercise 6.2: Ex06_02.cpp
2 #include <iostream>
3 using namespace std;
4 
5 int cube( int y ); // function prototype
6 
7 int main()
8 {
9    int x = 0;
10 
11   for ( x = 1; x <= 10; x++ ) // loop 10 times
12      cout << "cube(" << x << ") = " << cube( x ) << endl; // calculate cube of x and output results
13   } // end main
14 
15   // definition of function cube
16   int cube( int y )
17   {
18      return y * y * y;
19   } // end function cube
```

Fig. 6.33 | Program for Exercise 6.2.

## 6.3

Write a program that tests whether the examples of the math library function calls shown in Fig. 6.2 actually produce the indicated results.

## 6.4

Give the function header for each of the following functions:

- a) Function hypotenuse that takes two double-precision, floating-point arguments, side1 and side2, and returns a double-precision, floating-point result.
- b) Function smallest that takes three integers, x, y and z, and returns an integer.
- c) Function instructions that does not receive any arguments and does not return a value. [Note: Such functions are commonly used to display instructions to a user.]
- d) Function intToDouble that takes an integer argument, number, and returns a double-precision, floating-point result.

## 6.5

Give the function prototype (without parameter names) for each of the following:

- a) The function described in Exercise 6.4(a).
- b) The function described in Exercise 6.4(b).
- c) The function described in Exercise 6.4(c).
- d) The function described in Exercise 6.4(d).

## 6.6

Write a declaration for each of the following:

- a) Integer count that should be maintained in a register. Initialize count to 0.
- b) Double-precision, floating-point variable lastVal that is to retain its value between calls to the function in which it’s defined.

## 6.7

Find the error(s) in each of the following program segments, and explain how the error(s) can be corrected (see also Exercise 6.47):

- a) 
  ```cpp
  int g()
  {
     cout << "Inside function g" << endl;
     int h()
     {
        cout << "Inside function h" << endl;
     }
  }
  ```

- b) 
  ```cpp
  int sum( int x, int y )
  {
     int result = 0;
     result = x + y;
  }
  ```

- c) 
  ```cpp
  int sum( int n )
  {
     if ( 0 == n )
        return 0;
     else
        n + sum( n - 1 );
  }
  ```

- d) 
  ```cpp
  void f( double a );
  {
     float a;
     cout << a << endl;
  }
  ```

- e) 
  ```cpp
  void product()
  {
     int a = 0;
     int b = 0;
     int c = 0;
     cout << "Enter three integers: ";
     cin >> a >> b >> c;
     int result = a * b * c;
     cout << "Result is " << result;
     return result;
  }
  ```

## 6.8

Why would a function prototype contain a parameter type declaration such as double &?

## 6.9

(True/False) All arguments to function calls in C++ are passed by value.

## 6.10

Write a complete program that prompts the user for the radius of a sphere, and calculates and prints the volume of that sphere. Use an inline function sphereVolume that returns the result of the following expression: ( 4.0 / 3.0 * 3.14159 * pow( radius, 3 ) ).

## Answers to Self-Review Exercises

### 6.1

a) functions, classes; b) function call; c) local variable. d) return. e) void. f) scope. g) returning, return expression; or encountering the closing right brace of a function. h) function prototype. i) rand. j) srand. k) register. l) global. m) static. n) recursive. o) base. p) overloading. q) unary scope resolution operator ( :: ). r) const. s) template.

### 6.2

a) block scope. b) block scope. c) global namespace scope. d) global namespace scope. e) global namespace scope. f) function-prototype scope.

### 6.3

See the following program:

```cpp
// Exercise 6.3: Ex06_03.cpp
// Testing the math library functions.
#include <iostream>
using std::cout;
using std::endl;
#include <iomanip>
using namespace std;
int main()
{
   cout << fixed << setprecision( 1 );

   cout << "sqrt( " << 9.0 << " ) = " << sqrt( 9.0 );
   cout << "\nsqrt( " << 1.0 << " ) = " << setprecision( 6 )
      << exp( 1.0 ) << "\nexp( " << setprecision( 1 ) << 2.0 )
      << " ) = " << setprecision( 6 ) << exp( 2.0 );
   cout << "\nlog10( " << 2.718282 << " ) = " << setprecision( 1 )
      << log10( 2.718282 );
   cout << "\nlog( " << setprecision( 6 ) << 7.389056 << " ) = "
      << setprecision( 1 ) << log( 7.389056 );
   cout << "\nlog10( " << 10.0 << " ) = " << log10( 10.0 );
   cout << "\nfabs( " << 10.5 << " ) = " << fabs( 10.0 )
      << "\nfabs( " << -1.5 << " ) = " << fabs( -1.5 );
   cout << "\nceil( " << -8.76 << " ) = " << ceil( -8.76 );
   cout << "\nceil( " << 9.2 << " ) = " << ceil( 9.2 );
   cout << "\nfloor( " << -9.2 << " ) = " << floor( -9.2 );
   cout << "\nfloor( " << 9.8 << " ) = " << floor( 9.8 );
   cout << "\npow( " << 2.0 << " , " << 7.0 << " ) = " << pow( 2.0, 7.0 );
   cout << "\npow( " << 9.0 << " , " << 0.5 << " ) = " << pow( 9.0, 0.5 );
   cout << "\nfmod( " << 13.65 << " , " << "\nfmod( " << 2.6 << " , " << 0.2 << " ) = " << fmod( 2.6, 0.2 );
   cout << "\nsqrt( " << 0.0 << " ) = " << sqrt( 0.0 );
   cout << "\ncos( " << 0.0 << " ) = " << cos( 0.0 ) << endl;
} // end main
```

```
sqrt(9.0) = 3.0
exp(1.0) = 2.718282
exp(2.0) = 7.389056
log2(7.288282) = 1.0
log10(1.0) = 0.0
log10(10.0) = 1.0
log10(100.0) = 2.0
floor(9.8) = 9.0
fabs(-9.0) = 9.0
fabs(-8.8) = 8.8
ceil(-9.0) = -9.0
ceil(-9.8) = -9.0
floor(9.2) = 9.0
floor(-9.2) = -10.0
fabs(-8.8) = 8.8
pow(2.0, 3.0) = 8.0
pow(9.0, 0.5) = 3.0
fmod(2.600, 1.200) = 0.200
sin(0.0) = 0.0
cos(0.0) = 1.0
tan(0.0) = 0.0
```

### 6.4

- a) `double hypotenuse( double side1, double side2 )`
- b) `int smallest( int x, int y, int z )`
- c) `void instructions()`
- d) `double intToDouble( int number )`

### 6.5

- a) `double hypotenuse( double, double );`
- b) `int smallest( int, int, int );`
- c) `void instructions();`
- d) `double intToDouble( int );`
- e) `double intToDouble( int );`

### 6.6

- a) `register int count = 0;`
- b) `static double lastVal;`

### 6.7

- a) **Error:** Function h is defined in function g.
  **Correction:** Move the definition of h out of the definition of g.

- b) **Error:** The function is supposed to return an integer, but does not.
  **Correction:** Place a `return` statement at the end of the function's body or delete variable result and place the following statement at the end of the function:
  `return x + y;`

- c) **Error:** The result of n + sum( n - 1 ) is not returned; sum returns an improper result.
  **Correction:** Rewrite the statement in the else clause as
  `return n + sum( n - 1 );`

- d) **Errors:** Semicolon after the right parenthesis that encloses the parameter list, and re-defining the parameter a in the function definition.
  **Corrections:** Delete the semicolon after the right parenthesis of the parameter list, and delete the declaration float a;

- e) **Error:** The function returns a value when it isn't supposed to.
  **Correction:** Eliminate the return statement or change the return type.

### 6.8

This creates a reference parameter of type "reference to double" that enables the function to modify the original variable in the calling function.

### 6.9

False. C++ enables pass-by-reference using reference parameters (and pointers, as we discuss in Chapter 8).
