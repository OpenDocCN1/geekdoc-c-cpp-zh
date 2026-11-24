+   - 2.1.9 What value is stored in the variable `name` by the following statement? (pp. 57–60)
+     `name = "Alexander" + " Q. " + "Smith";`
+   - 2.1.10 Write a statement that sends the value in variable `name` to the stream `cout`. (pp. 60–62)
+   - 2.1.11 What is printed by the following statement, given the value assigned to `name` in Exercise 2.1.10? (pp. 60–62)
+     `cout << name << " Jr." << endl;`
+   - 2.1.12 What are the two ways to write comments in C++? (pp. 62–63)

# ## 2.2 Program Construction

We have looked at basic elements of C++ programs: identifiers, declarations, variables, constants, expressions, statements, and comments. Now let's see how to collect these elements into a program. As you saw earlier, C++ programs are made up of functions, one of which must be named `main`. A program also can have declarations that lie outside of any function. The syntax template for a program looks like this:

![](bbox=[0.22, 0.48, 0.44, 0.6])

A function definition consists of the function heading and its body, which is delimited by left and right braces:

![](bbox=[0.22, 0.71, 0.37, 0.83])

Here's an example of a program with just one function, the `main` function: