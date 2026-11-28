```
int main (int argc, char* argv[])
{
    ...
}
```

where argv (the array of command-line arguments) might also be defined as char**. Note that the return type int is required.

You may, but are not required to, end main() with a return statement. Unlike C, C++ defines an implicit return 0;

at the end of main(). This means that every program that leaves main() without a return statement is successful. Any value other than 0 represents a kind of failure (see Section 5.8.2, page 162, for predefined values). Therefore, my examples in this book have no return statement at the end of main().

To end a C++ program without returning from main(), you usually should call exit(), quick_exit() (since C++11), or terminate(). See Section 5.8.2, page 162. for details.