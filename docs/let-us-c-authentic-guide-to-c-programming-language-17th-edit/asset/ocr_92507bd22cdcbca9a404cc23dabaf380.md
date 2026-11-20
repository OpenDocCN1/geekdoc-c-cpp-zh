```
int f1()
{
    int x = 0;
    return x;
}
int main()
{
    f1();
    f2(7);
    f3();
    f4(0,0);
}
```

If you go through the program, you can notice three problems immediately. These are:

+   - (a) Though promised, f1() doesn't return a value.
+   - (b) The parameter x passed to f2() is not being used anywhere.
+   - (c) The control can never reach x++ in f3().

If we compile the program, we should expect warnings indicating the above problems. However, this should not happen since we have suppressed the warnings using the #pragma directives.

If we replace the '-' sign with a '+', then these warnings would be flashed on compilation. Though it is a bad practice to suppress warnings, at times, it becomes useful to suppress them. For example, while compiling a big program you may first want to eliminate all errors and then turn your attention to the warnings. At such times, you may suppress the warnings. Once you have eliminated all errors, then you may turn on the warnings and attend to them.

# The Build Process

There are many steps involved in converting a C program into an executable form. Figure 12.1 shows these different steps along with the files created during each stage. Many software development tools hide some of these from us. However, if you understand these steps it will make you a better programmer.