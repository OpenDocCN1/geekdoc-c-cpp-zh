So, let's tackle the problem of argument errors with area(). We have two obvious alternatives:

+   a. Let the caller of area() deal with bad arguments.

+   b. Let area() (the called function) deal with bad arguments.

# 5.5.1 The caller deals with errors

Let's try the first alternative ("Let the user beware!") first. That's the one we'd have to choose if area() was a function in a library where we couldn't modify it. For better or worse, this is the most common approach.

Protecting the call of area(x,y) in main() is relatively easy:

```
if (x<=0) error("non-positive x'");
if (y<=0) error("non-positive y'");
int area1 = area(x,y);
```

Really, the only question is what to do if we find an error. Here, we have called a function error() which we assume will do something sensible. In fact, in std_lib_facilities.h we supply an error() function that by default terminates the program with a system error message plus the string we passed as an argument to error(). If you prefer to write out your own error message or take other actions, you can catch runtime_error (§5.6.2, §7.3, §7.8, §B.2.1). This approach suffices for most student programs and is an example of a style that can be used for more sophisticated error handling.

If we didn't need separate error messages about each argument, we would simplify:

```
if (x<=0 || y<=0) error("non-positive area() argument"); // || means "or"
int area1 = area(x,y);
```

To complete protecting area() from bad arguments, we have to deal with the calls through framed_area(). We could write

```
if (z<=2)
    error("non-positive 2nd area() argument called by framed_area()");
int area2 = framed_area(1,z);
if (y<=2 || z<=2)
    error("non-positive argument called by framed_area()");
int area3 = framed_area(y,z);
```

This is messy, but there is also something fundamentally wrong. We could write this only by knowing exactly how framed_area() used area(). We had to know that framed_area() subtracted 2 from each argument. We shouldn't have to know such details! What if someone modified framed_area() to use 1 instead of 2? Someone