```
/* calling method to get the max value */
ret = [sampleClass max:x andNumB:y];
NSLog(@"Max value is : %d\n", ret );
return 0;
}
```

# FUNCTION ARGUMENTS

If a function accepts arguments, it must define variables that accept the arguments' values in Objective-C. In Objective-C, these variables are known as the function's formal parameters.

The formal parameters operate similarly to other local variables within the function, generated upon entrance and removed upon departure.

There are two methods for passing arguments to a function when calling it.

| Sr. No. | Call Type and Description |
| :--- | :--- |
| 1 | Call by value
This method replicates the real value of an argument into the function's formal parameter. Changes to the parameter within the function do not affect the argument in this case. |
| 2 | Call by reference
This method inserts an argument's address into the formal parameter. The address is utilized within the function to obtain the actual parameter used in the call. This signifies that changes to the parameter affect the argument. |

To pass arguments, Objective-C employs call by value by default. In general, this implies that code within a function cannot change the arguments used to call the function, and the preceding example is utilized the same way when using the max() function.

# BLOCKS IN OBJECTIVE-C

An Objective-C class is a type of object that combines data with associated functionality. It is sometimes more appropriate to express a single job or unit of action rather than the collection of methods.

The addition of blocks to C, Objective-C, and C++ has made it possible to create separate chunks of code that can be handed to methods and functions like values. Add blocks to collections like NSArray or NSDictionary as they are Objective-C objects. They are comparable to closures or lambdas in other programming languages since they may also catch values from the surrounding scope.