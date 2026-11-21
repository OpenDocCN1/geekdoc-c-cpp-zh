One very commonly used formatting function is width. For example, consider the following call to width made by the stream cout:

```
cout << "Start Now";
cout.width(4);
cout << 7 << endl;
```

This code causes the following line to appear on the screen:

![](bbox=[0.25, 0.2, 0.45, 0.23])

This output has exactly three spaces between the letter 'w' and the number 7. The width function tells the stream how many spaces to use when giving an item as output. In this case the item (namely, the number 7) occupies only one space, and width said to use four spaces, so three of the spaces are blank. If the output requires more space than you specified in the argument to width, then as much additional space as is needed will be used. The entire item is always output, no matter what argument you give to width.

A call to width applies only to the next item that is output. If you want to output 12 numbers, using four spaces to output each number, then you must call width 12 times. If this becomes a nuisance, you may prefer to use the manipulator setw that is described in the next subsection.

Any flag that is set may be unset. To unset a flag, you use the function unsetf. For example, the following will cause your program to stop including plus signs on positive integers that are output to the stream cout:

```
cout.unsetf(ios::showpos);
```

# Flag Terminology

Why are the arguments to setf, such as ios::showpoint, called flags? And what is meant by the strange notation ios::?

The word flag is used for something that can be turned on or off. The origin of the term apparently comes from some phrase similar to “when the flag is up, do it.” Or perhaps the term was “when the flag is down, do it.” Moreover, apparently nobody can recall what the exact originating phrase was because programmers now say “when the flag is set” and that does not conjure up any picture. In any event, when the flag ios::showpoint is set (that is, when it is an argument to setf), the stream that called the setf function will behave as described in Display 6.5; when any other flag is set (that is, given as an argument to setf), that signals the stream to behave as Display 6.5 specifies for that flag.

The explanation for the notation ios:: is rather mundane for such exotic notation. The ios indicates that the meaning of terms such as fixed or showpoint is the meaning they have when used with an input or output stream. The notation :: means “use the meaning of what follows the :: in the context of what comes before the ::.” We will say more about this :: notation later in this book.