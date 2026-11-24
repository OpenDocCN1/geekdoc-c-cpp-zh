
the start of each of your programs:

```
#include <stdio.h>
```

Without this line, the compiler can assume `printf()` and `scanf()` take a fixed number of arguments, which could result in incorrect code being generated.

The compiler automatically converts your arguments to the appropriate types when a function is called, but only if you have placed the function’s definition or have declared the function and its argument types before the call.

Here are some reminders and suggestions about functions:

- 1. Remember that, by default, the compiler assumes that a function returns an `int`.
- 2. When defining a function that returns an `int`, define it as such.
- 3. When defining a function that doesn’t return a value, define it as `void`.
- 4. The compiler converts your arguments to agree with the ones the function expects only if you have previously defined or declared the function.
- 5. To play it safe, declare all functions in your program, even if they are defined before they are called. (You might decide later to move them somewhere else in your file or even to another file.)

## Checking Function Arguments

The square root of a negative number takes you away from the realm of real numbers and into the area of imaginary numbers. So what happens if you pass a negative number to your `squareRoot` function? The fact is, the Newton–Raphson process would never converge; that is, the value of `guess` would not get closer to the correct value of the square root with each iteration of the loop. Therefore, the criteria set up for termination of the `while` loop would *never* be satisfied, and the program would enter an infinite loop. Execution of the program would have to be abnormally terminated by typing in some command or pressing a special key combination (such as Ctrl+C).

Obviously, you should modify the program to correctly account for this situation. You could put the burden on the calling routine and mandate that it never pass a negative argument to the `squareRoot()` function. Although this approach might seem reasonable, it does have its drawbacks. Eventually, you would develop a program that used the `squareRoot()` function but which forgot to check the argument before calling the function. If a negative number were then passed to the function, the program would go into an infinite loop as described and would have to be aborted.

A much wiser and safer solution to the problem is to place the onus of checking the value of the argument on the `squareRoot()` function itself. In that way, the function is “protected” from *any* program that uses it. A reasonable approach to take is to check the value of the argument x inside the function and then (optionally) display a message if the argument is negative. The function can then immediately return without performing its calculations. As an indication to the calling routine that the squareRoot() function did not work as expected, a value not normally returned by the function could be returned.¹

- 1. The square root routine in the standard C library is called sqrt() and it returns a domain error if a negative argument is supplied. The actual value that is returned is implementation-defined. On some systems, if you try to display such a value, it displays as nan, which means not a number.

The following is a modified squareRoot() function, which tests the value of its argument and which also includes a prototype declaration for the absoluteValue() function as described in the previous section.

Click here to view code image

```
/* Function to compute the square root of a number.
 If a negative argument is passed, then a message
 is displayed and -1.0 is returned. */
float squareRoot (float x)
{
    const float epsilon = .00001;
    float guess = 1.0;
    float absoluteValue (float x);

    if ( x < 0 )
    {
        printf ("Negative argument to squareRoot.\n");
        return -1.0;
    }

    while ( absoluteValue (guess * guess - x) >= epsilon )
        guess = ( x / guess + guess ) / 2.0;

    return guess;
}
```

If a negative argument is passed to the preceding function, an appropriate message is displayed, and the value -1.0 is immediately returned to the calling routine. If the argument is not negative, calculation of the square root proceeds as previously described.

As you can see from the modified squareRoot() function (and as you also saw in the last example from Chapter 6, “Working with Arrays”), you can have more than one return statement in a function. Whenever a return is executed, control is immediately sent back to the calling function; any program statements in the function that appear after the return are not executed. This fact also makes the `return` statement ideal for use by a function that does not return a value. In such a case, as noted earlier in this chapter, the `return` statement takes the simpler form

```
return;
```

because no value is to be returned. Obviously, if the function is supposed to return a value, this form cannot be used to return from the function.

## Top-Down Programming

The notion of functions that call functions that in turn call functions, and so on, forms the basis for producing good, structured programs. In the `main()` routine of Program 7.8, the `squareRoot()` function is called several times. All the details concerned with the actual calculation of the square root are contained within the `squareRoot()` function itself, and not within `main()`. Thus, you can write a call to this function before you even write the instructions of the function itself, as long as you specify the arguments that the function takes and the value that it returns.

Later, when proceeding to write the code for the `squareRoot()` function, this same type of top-down programming technique can be applied: You can write a call to the `absoluteValue()` function without concerning yourself at that time with the details of operation of that function. All you need to know is that you can develop a function to take the absolute value of a number.

The same programming technique that makes programs easier to write also makes them easier to read. Thus, the reader of Program 7.8 can easily determine upon examination of the `main()` routine that the program is simply calculating and displaying the square root of three numbers. She need not sift through all of the details of how the square root is actually calculated to glean this information. If she wants to get more involved in the details, she can study the specific code associated with the `squareRoot()` function. Inside that function, the same discussion applies to the `absoluteValue()` function. She does not need to know how the absolute value of a number is calculated to understand the operation of the `squareRoot()` function. Such details are relegated to the `absoluteValue()` function itself, which can be studied if a more detailed knowledge of its operation is desired.

## Functions and Arrays

As with ordinary variables and values, it is also possible to pass the value of an array element and even an entire array as an argument to a function. To pass a single array element to a function (which is what you did in Chapter 6 when you used the `printf()` function to display the elements of an array), the array element is specified as an argument to the function in the normal fashion. So, to take the square root of `averages[i]` and assign the result to a variable called sq_root_result, a statement such as

Click here to view code image

```
sq_root_result = squareRoot (averages[i]);
```

does the trick.

Inside the squareRoot() function itself, nothing special has to be done to handle single array elements passed as arguments. In the same manner as with a simple variable, the value of the array element is copied into the value of the corresponding formal parameter when the function is called.

Passing an entire array to a function is an entirely new ball game. To pass an array to a function, it is only necessary to list the name of the array, without any subscripts, inside the call to the function. As an example, if you assume that gradeScores has been declared as an array containing 100 elements, the expression

```
minimum (gradeScores)
```

in effect passes the entire 100 elements contained in the array gradeScores to the function called minimum(). Naturally, on the other side of the coin, the minimum() function must be expecting an entire array to be passed as an argument and must make the appropriate formal parameter declaration. So the minimum() function might look something like this:

Click here to view code image

```
int minimum (int values[100])
{
   ...
   return minValue;
}
```

The declaration defines the function minimum() as returning a value of type int and as taking as its argument an array containing 100 integer elements. References made to the formal parameter array values reference the appropriate elements inside the array that was passed to the function. Based upon the function call previously shown and the corresponding function declaration, a reference made to values[4], for example, would actually reference the value of gradeScores[4].

For your first program that illustrates a function that takes an array as an argument, you can write a function minimum to find the minimum value in an array of 10 integers. This function, together with a main() routine to set up the initial values in the array, is shown in Program 7.9.

## Program 7.9 Finding the Minimum Value in an Array

Click here to view code image
