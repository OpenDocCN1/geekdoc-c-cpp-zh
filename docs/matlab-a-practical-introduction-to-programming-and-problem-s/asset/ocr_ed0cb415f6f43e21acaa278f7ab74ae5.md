error message is generated when it attempts to refer to the fourth element. Note that the script gives an explanation of the error, and it gives the line number in the script in which the error occurred.

```
>> runtimeEx
3
4
5
??? Attempted to access vec(4); index out of bounds because
numel(vec) = 3.
Error in ==> runtimeEx at 6
disp(vec(i))
```

Logical errors are more difficult to locate, because they do not result in any error message. A logical error is a mistake in reasoning by the programmer, but it is not a mistake in the programming language. An example of a logical error would be dividing by 2.54 instead of multiplying to convert inches to centimeters. The results printed or returned would be incorrect, but this might not be obvious.

All programs should be robust and should wherever possible anticipate potential errors, and guard against them. For example, whether there is input into a program, the program should error-check and make sure that the input is in the correct range of values. Also, before dividing, any denominator should be checked to make sure that it is not zero.

Despite the best precautions, there are bound to be errors in programs.

# 6.5.2 Tracing

Many times, when a program has loops and/or selection statements and is not running properly, it is useful in the debugging process to know exactly which statements have been executed. For example, following is a function that attempts to display “In middle of range” if the argument passed to it is in the range 3 to 6, and “Out of range” otherwise.

```
testfalse.m
function testfalse(x)
% testfalse will test the debugger
% Format: testfalse(Number)
if 3 < x < 6
    disp('In middle of range')
else
    disp('Out of range')
end
end
```