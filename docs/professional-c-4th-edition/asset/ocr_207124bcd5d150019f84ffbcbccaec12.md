+   - Read this book from cover to cover: Learn the C++ language intimately, especially pointers and memory management. Then, recommend this book to your friends and coworkers so they avoid bugs too.
+   - Design before you code: Designing while you code tends to lead to convoluted designs that are harder to understand and are more error-prone. It also makes you more likely to omit possible edge cases and error conditions.
+   - Do code reviews: In a professional environment, every single line of code should be peer-reviewed. Sometimes it takes a fresh perspective to notice problems.
+   - Test, test, and test again: Thoroughly test your code, and have others test your code! They are more likely to find problems you haven't thought of.
+   - Write automated unit tests: Unit tests are designed to test isolated functionality. You should write unit tests for all implemented features. Run these unit tests automatically as part of your continuous integration setup, or automatically after each local compilation. Chapter 26 discusses unit testing in detail.
+   - Expect error conditions, and handle them appropriately: In particular, plan for and handle errors when working with files. They will occur. See chapters 13 and 14.
+   - Use smart pointers to avoid memory leaks: Smart pointers automatically free resources when they are not needed anymore.
+   - Don't ignore compiler warnings: Configure your compiler to compile with a high warning level. Do not blindly ignore warnings. Ideally, you should enable an option in your compiler to treat warnings as errors. This forces you to address each warning.
+   - Use static code analysis: A static code analyzer helps you to pinpoint problems in your code by analyzing source code. Ideally, static code analysis is done automatically by your build process to detect problems early.
+   - Use good coding style: Strive for readability and clarity, use meaningful names, don't use abbreviations, add code comments (not only interface comments), use the override keyword, and so on. This makes it easier for other people to understand your code.

# PLANNING FOR BUGS

Your programs should contain features that enable easier debugging when the inevitable bugs arise. This section describes these features and presents sample implementations, where appropriate, that you can incorporate into your own programs.

# Error Logging

Imagine this scenario: You have just released a new version of your flagship product, and one of the first users reports that the program “stopped working.” You attempt to pry more information from the user, and eventually discover that the program died in the middle of an operation. The user can’t