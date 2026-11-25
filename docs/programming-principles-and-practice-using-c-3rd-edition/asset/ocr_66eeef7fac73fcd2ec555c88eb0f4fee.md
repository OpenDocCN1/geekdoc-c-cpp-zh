Before answering those questions, look at the calculation of the ratio in the code above. It looks innocent enough. Did you notice something wrong with it? If not, look again: area3 will be 0, so that double(area1)/area3 divides by zero. This leads to a hardware-detected error that terminates the program with some cryptic message relating to hardware. This is the kind of error that you – or your users – will have to deal with if you don't detect and deal sensibly with run-time errors. Most people have low tolerance for such “hardware violations” because to anyone not intimately familiar with the program all the information provided is “Something went wrong somewhere!” That’s insufficient for any constructive action, so we feel angry and would like to yell at whoever supplied the program.

So, let's tackle the problem of argument errors with area(). We have two obvious alternatives:

+   • Let the caller of area() deal with bad arguments.

+   • Let area() (the called function) deal with bad arguments.

# 4.5 The caller deals with errors

Let's try the first alternative (“Let the user beware!”) first. That's the one we'd have to choose if area() was a function in a library where we couldn't modify it. For better or worse, this is the most common approach.

Protecting the call of area(x,y) in main() is relatively easy:

```
if (x<=0)
    error("non-positive x");
if (y<=0)
    error("non-positive y");
int area1 = area(x,y);
```

Really, the only question is what to do if we find an error. Here, we have called a function error() which we assume will do something sensible. In fact, in PP_support we supply an error() that by default terminates the program with a system error message plus the string we passed as an argument to error(). If you prefer to write out your own error message or take other actions, you catch runtime_error (§4.6.3, §6.3, §6.7). This approach suffices for most student programs and is an example of a style that can be used for more sophisticated error handling.

If we didn't need separate error messages for each argument, we would simplify:

```
if (x<=0 || y<=0)       // if means 'or'
    error("non-positive area) argument");
int area1 = area(x,y);
```

To complete protecting area() from bad arguments, we have to deal with the calls through framed_area(). We could write

```
if (x<=2)
    error("non-positive 2nd area) argument called by framed_area()");
int area2 = framed_area(1,z);
...
if (y<=2 || z<=2)
    error("non-positive area) argument called by framed_area()");
int area3 = framed_area(y,z);
```