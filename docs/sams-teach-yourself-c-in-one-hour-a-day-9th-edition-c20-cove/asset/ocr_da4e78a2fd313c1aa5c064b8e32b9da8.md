To compile C++20-specific code using `g++` or `clang++`, append the parameter `-std=c++20` to the command line:

```
g++ -o hello Hello.cpp -std=c++20
```

or

```
clang++ -o hello Hello.cpp -std=c++20
```

You will need it when compiling code that uses C++20 features.

If you're using macOS with Xcode, then you can build and run your application by selecting Product, Run.

Your program composed in Xcode should look similar to the one illustrated in Figure 1.1.

![](bbox=[0.15, 0.38, 0.84, 0.66])

**Figure 1.1** A simple “Hello World” C++ program edited in Xcode 12.5 on macOS.

# Tip

To compile C++20 code in Xcode, you need to explicitly enable it by setting C++ Language Dialect to c++20. You can find this option under Build Settings.

If you're using Microsoft Visual Studio on Windows, press Ctrl+F5 to run your program directly via the IDE. This compiles, links, and executes your application.

Your program composed in Microsoft Visual Studio should look similar to the one illustrated