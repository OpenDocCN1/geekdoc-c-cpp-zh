
will print out

```
2.72
1.41
```

You might wonder what happens if you print a number with more digits before the decimal point than the precision provided to setprecision. The answer depends on whether you are printing a floating point number or an integer. An integer is printed in full, and a floating point number is printed in scientific notation with the requested number of digits:

```cpp
cout << setprecision( 2 ) << 1234.0 << endl;
```

Results in the text

```
1.2e3
```

That e3, by the way, is the same thing as writing 10³.

```cpp
cout << setprecision( 2 ) << 1234 << endl;
```

Results in the text

```
1234
```

## What do you do about money?

You might have noticed that so far, there really hasn't been a good way of printing numbers that represent money, where you typically want to always have two decimal places, but you never want to have any rounding.

The short answer is that you probably shouldn't store money in a double anyway! The reason is that double values are not perfectly precise, so small rounding errors can get introduced, shaving off parts of a cent here or there. For most applications, a better way to store money is to store the total number of cents in an integer. When you want to display the value, for perfect precision, you can then divide by 100 to get the number of dollars, and use modulus to get the number of cents, and display each value separately.

```cpp
int cents = 1001; // $10.01
cout << cents / 100 << "." << cents % 100;
```

It would, of course, make sense to create a standard helper function that does this calculation for you and a class that stores money, hiding the precise details of what numerical format is used.

## Output in different bases

When programming, you frequently want to display numbers in octal or hexadecimal. You can use the setbase function to do so. When inserted into a stream, setbase sets the base to 8, 10, or 16. For instance,

```cpp
cout << "0x" << setbase( 16 ) << 32 << endl;
```

will print out

0x20

Which is 32 written in hexadecimal. Note that you can use dec, oct, and hex as shorthand for setbase( 10 ), setbase( 8 ), and setbase( 16 ) respectively when inserting into a stream.

While the code above explicitly prints the 0x, you can use setiosflags to indicate that cout should display the base automatically. If you pass the result of setiosflags( ios_base::showbase ) into cout, then decimal numbers will be displayed normally, hex numbers will be prefixed with 0x, and octal numbers will be prefixed with 0.

```cpp
cout << setiosflags( ios_base::showbase ) << setbase( 16 ) << 32 << endl;
```

will print out

0x20

Like setprecision, the changes made by setiosflags are permanent. You can disable the prefix using noshowbase as an argument.

With these tools in hand, you should have the ability to create much more pleasing output!

## Chapter 31: Exceptions and Error Reporting

As you build larger programs, you will need a clean way to handle error reporting from your functions. There are two classic ways of reporting errors: using error codes and using exceptions. Using error codes doesn't require any new language features, but it means that each function (that can fail) returns an error code (or a success code) that indicates the result of the function. This technique has the advantage of being relatively simple to understand:

```cpp
int failableFunction ();
const int result = failableFunction();
if ( result != 0 )
{
    cout << "Function call failed: " << result;
}
```

On the other hand, this error code handling technique has the disadvantage of requiring each function to return an error code, even if you want to get another value from the function. In order to have a function return a computed value, you need to use a reference or pointer parameter:

```cpp
int failableFunction (int& out_val);
int res_val;
const int result = failableFunction( res_val );
if ( result != 0 )
{
    cout << "Function call failed: " << result;
}
else
{
    // use the res_val to do something
}
```

Although this approach works, the code no longer shows the natural flow you'd expect.

Exceptions, on the other hand, are an entirely new language feature. The way exceptions work is that when a function wants to report an error, it immediately stops executing and throws an exception. When an exception is thrown, the program searches for an exception handler, which will handle the exception.

One way to think about what an exception means is to imagine that the function immediately returns, without returning a value. Moreover, instead of returning to the caller of the function, execution returns to the place that can actually handle the exception. If there is nowhere to return to, then the program will crash due to an unhandled exception. Otherwise, it will return to the point that handles the exception, and the program will continue from there. This allows you to write code that has a single place to which any failure will "return", handling them all at once.

In order to specify where a failed function should return to, you use a try/catch block:

```cpp
try
{
    // code that can fail by throwing an exception
}
catch ( ... )
{
    // place where the exception is handled (i.e. where the function
    // returns to)
}
```

Any function in the `try` block can throw an exception that will be handled in the `catch` block. There may be multiple kinds of exceptions, each a different class, which allows you to write multiple `catch` blocks, each of which handles a different kind of failure. If you `catch ( ... )` as in the above code, then any exception not caught by another, more specific, `catch` block will be handled by that `catch` block. You can think of `...` as a catch all. The first `catch` block that can handle an exception will handle that exception, so if you want to have a catch all, you should put it last, after all other `catch` blocks:

```cpp
try
{
    // code that can fail by throwing an exception
}
catch ( const FileNotFoundException& e )
{
    // Handle failures due to not being able to find a file
}
catch ( const HardDriveFullException& e )
{
    // Handle failures due to running out of space on the hard drive
}
catch ( ... )
{
    // place where other exceptions are handled (i.e. where the function
    // returns to)
}
```

### Releasing resources during exceptions

If you call a function that throws an exception, you do not necessarily need to catch the exception—the exception will propagate out from your function, and it may find a catch block in a higher-level function. This is perfectly valid, as long as you don't need to do anything in response to the exception. As a matter of fact, you often *don't* need to do anything because the destructors of all local objects are called when a function is exited due to an exception. For example:

```cpp
int callFailableFunction ()
{
    const string val ( "abc" );
    // call code that throws an exception
    failableFunction();
}

int main ()
{
    try
    {
        callFailableFunction();
    }
    catch ( ... )
    {
        // handle failure
    }
}
```

Here, if failableFunction throws an exception, then the string val, constructed in callFailableFunction, will be destroyed when the exception is thrown, cleaning up any resources that weren't allocated to store the string. This feature is called stack unwinding—each stack frame that doesn't catch the exception is cleaned up, or unwound, by calling the destructors for each object in that frame. Remember, even if you didn't explicitly write a destructor, the object has the default destructor that will do some cleanup.

### Manual cleanup of resources in a catch block

Sometimes you actually need to clean up some resource manually when an exception is thrown. In most cases, you should try to write a guard object that cleans up that resource, but if you don't have this option, you can always catch the exception, do the cleanup, and then rethrow the exception. For example:

```cpp
int callFailableFunction ()
{
    const int* val = new int;
    // call code that throws an exception
    try
    {
        failableFunction();
    }
    catch ( ... )
    {
        delete val;
        // Notice the use of throw; to rethrow the exception
        throw;
    }
    delete val; // notice that we have to put delete here, too.
    // The catch block does not execute if there is no
    // exception. The only way to ensure that code is always
    // run is to put it in the destructor of a local object.
}

int main ()
{
    try
    {
        callFailableFunction();
    }
    catch ( ... )
    {
        // handle failure
    }
}
```

### Throwing exceptions

So far, you've seen lots about how to catch and handle an exception—but how do you create an
