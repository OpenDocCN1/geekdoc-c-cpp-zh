write to the screen, but cerr isn’t optimized so it is more resilient to errors, and on some operating systems it can be diverted to a different target, such as a file. Using cerr also has the simple effect of documenting that what we write relates to errors. Consequently, we use cerr for error messages.

As it happens, out of range is not a runtime error, so catching runtime error does not deal with the out of range errors that we might get from misuse of vectors and other standard library container types. However, both out of range and runtime error are “exceptions,” so we can catch exception to deal with both:

```
int main()
try {
    //our program
    return 0; // 0 indicates success
}
catch (exception& e) {
    cerr << "error: " << e.what() << '\n';
    keep_window_open();
    return 1; // 1 indicates failure
}
catch (...) {
    cerr << "Oops: unknown exception!\n";
    keep_window_open();
    return 2;
}
```

We added catch(...) to handle exceptions of any type whatsoever.

Dealing with exceptions of both type out of range and type runtime error through a single type exception, said to be a common base (supertypes) of both, is a most useful and general technique that we will explore in Chapters 13–16.

Note again that the return value from main() is passed to “the system” that invoked the program. Some systems (such as Unix) often use that value, whereas others (such as Windows) typically ignore it. A zero indicates successful completion and a nonzero return value from main() indicates some sort of failure.

When you use error(), you’ll often wish to pass two pieces of information along to describe the problem. In that case, just concatenate the strings describing those two pieces of information. This is so common that we provide a second version of error() for that:

```
void error(string s1, string s2)
{
    throw runtime_error(s1+s2);
}
```