# ASan - Address Sanitizer

ASan is Address Sanitizer, a Clang tool that you can add to your program's build to help you debug memory issues in your running program. ASan can be used in command-line builds with Clang, is integrated with other sanitizer tools in Xcode through checkboxes in the Scheme→Diagnostics panel, and at the time of writing ASan is also being integrated into new versions of Visual Studio. It covers much of the same memory error checking surface as Valgrind, but it's faster and has some limited support outside of Linux. It's partially built into your program (instrumented), but also uses an external ASan library that requires Clang for linking.

```
clang -fsanitize=address -g leaky.c -o ./my_program
./my_program
```

Running the program will give us the same errors caught as Valgrind, and with more detailed information.

![](bbox=[0.031, 0.52, 0.922, 0.75])

Figure 11.2. ASan's output about the invalid memory access even visualises the nearby valid and invalid memory locations.

You can compile your program with optimisation flags at -O1 or higher to get better performance with ASan. ASan will deliberately crash your program after detecting the first error. For development builds it can be handy to always build with ASan, as it's not too slow to work with, and can catch errors before they get