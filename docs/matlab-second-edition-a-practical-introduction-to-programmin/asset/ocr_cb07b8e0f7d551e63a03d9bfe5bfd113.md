# 2.7.2 Calling a function

The following is an example of a call to this function in which the value returned is stored in the default variable ans:

```
>> calcarea(4)
ans =
50.2655
```

Technically, calling the function is done with the name of the file in which the function resides. To avoid confusion, it is easiest to give the function the same name as the file name, so that is how it will be presented in this book. In this example, the function name is calcarea and the name of the file is calcarea.m. The result returned from this function can also be stored in a variable in an assignment statement; the name could be the same as the name of the output argument in the function itself, but that is not necessary. So, for example, either of these assignments would be fine:

```
>> area = calcarea(5)
area =
78.5398
```

```
>> myarea = calcarea(6)
myarea =
113.0973
```

The value returned from the calcarea function could also be printed using either disp or fprintf:

```
>> disp(calcarea(4))
50.2655
```

```
>> fprintf('The area is %.1f\n', calcarea(4))
The area is 50.3
```

> The printing is not done in the function itself; rather, the function returns the area and then an output statement can print or display it.

Using help with the function displays the contiguous block of comments under the function header. It is useful to put the format of the call to the function in this block comment:

```
>> help calcarea
calcarea calculates the area of a circle
Format of call: calcarea(radius)
Returns the area
```

Many organizations have standards regarding what information should be included in the block comment in a function. These can include:

+   - Name of the function
+   - Description of what the function does
+   - Format of the function call
+   - Description of input arguments
+   - Description of output argument