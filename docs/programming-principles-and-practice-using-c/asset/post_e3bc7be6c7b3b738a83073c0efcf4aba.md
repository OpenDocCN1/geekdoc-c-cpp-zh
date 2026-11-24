
using std::string; // string means std::string
using std::cout; // cout means std::cout
// ...

That construct is called a using declaration; it is the programming equivalent to using plain “Greg” to refer to Greg Hansen, when there are no other Gregs in the room.

Sometimes, we prefer an even stronger “shorthand” for the use of names from a namespace: “If you don’t find a declaration for a name in this scope, look in std.” The way to say that is to use a using directive:

```
using namespace std; // make names from std directly accessible
```

So we get this common style:

```
#include <string> // get the string library
#include <istream> // get the iostream library
using namespace std; // make names from std directly accessible

int main()
{
    string name;
    cout << "Please enter your first name\n";
    cin >> name;
    cout << "Hello, " << name << '\n';
}
```

The cin is std::cin, the string is std::string, etc. As long as you use std_lib_facilities.h, you don’t need to worry about standard headers and the std namespace.

It is usually a good idea to avoid using directives for any namespace except for a namespace, such as std, that’s extremely well known in an application area. The problem with overuse of using directives is that you lose track of which names come from where, so you again start to get name clashes. Explicit qualification with namespace names and using declarations doesn’t suffer from that problem. So, putting a namespace directive in a header file (so that users can’t avoid it) is a very bad habit. However, to simplify our initial code we did place a using directive for std in std_lib_facilities.h. That allowed us to write

```
#include "std_lib_facilities.h"

int main()
{
    string name;
    cout << "Please enter your first name\n";
    cin >> name;
    cout << "Hello, " << name << '\n';
}
```

We promise never to do that for any namespace except std.

## Drill

- 1. Create three files: my.h, my.cpp, and use.cpp. The header file my.h contains

```
extern int foo();
void print_foo();
void print(int);
```

The source code file my.cpp #includes my.h and std_lib_facilities.h, defines print_foo() to print the value of foo using cout, and print(int) to print the value of i using cout.

The source code file use.cpp #includes my.h, defines main() to set the value of foo to 7 and print it using print_foo(), and to print the value of 99 using print(). Note that use.cpp does not #include std_lib_facilities.h as it doesn't directly use any of those facilities.

Get these files compiled and run. On Windows, you need to have both use.cpp and my.cpp in a project and use { char cc; cin>>cc; } in use.cpp to be able to see your output.

- 2. Write three functions swap_v(int,int), swap_r(int&,int&), and swap_cr(const int&, const int&). Each should have the body

```
{ int temp; temp = a, a=b; b=temp; }
```

where a and b are the names of the arguments.

Try calling each swap like this

```
int x = 7;
int y = 9;
swap(x,y); // replace ? by v, r, or cr
swap(7,9);
const int cx = 7;
const int cy = 9;
swap(cx,cy);
swap(7.7,9.9);
double dx = 7.7;
double dy = 9.9;
swap_3(dx,dy);
swap_1(dx,dy);
```

Which calls compiled, and why? After each swap that compiled, print the value of the arguments after the call to see if they were actually swapped. If you are surprised by a result, consult §8.6.

- 3. Write a program using a single file containing three namespaces X, Y, and Z so that the following main() works correctly:

```
int main()
{
 X::var = 7;
 X::print(); // print X's var
 using namespace Y;
 var = 9;
 print(); // print Y's var
 {
 using Z::var;
 using Z::print;
 var = 11;
 print(); // print Z's var
 }
 print(); // print Y's var
 X::print(); // print X's var
}
```

Each namespace needs to define a variable called var and a function called print() that outputs the appropriate var using cout.

## Review

- 1. What is the difference between a declaration and a definition?
- 2. How do we syntactically distinguish between a function declaration and a function definition?
- 3. How do we syntactically distinguish between a variable declaration and a variable definition?
- 4. Why can't you use the functions in the calculator program from Chapter 6 without declaring them first?
- 5. Is int a; a definition or just a declaration?
- 6. Why is it a good idea to initialize variables as they are declared?
- 7. What can a function declaration consist of?
- 8. What good does indentation do?
- 9. What are header files used for?
- 10. What is the scope of a declaration?
- 11. What kinds of scope are there? Give an example of each.
- 12. What is the difference between a class scope and local scope?
- 13. Why should a programmer minimize the number of global variables?
- 14. What is the difference between pass-by-value and pass-by-reference?
- 15. What is the difference between pass-by-reference and pass-by-const-reference?
- 16. What is a swap()?
- 17. Would you ever define a function with a vector<double>-by-value parameter?
- 18. Give an example of undefined order of evaluation. Why can undefined order of evaluation be a problem?
- 19. What do `x&&y` and `x||y`, respectively, mean?
- 20. Which of the following is standard-conforming C++: functions within functions, functions within classes, classes within classes, classes within functions?
- 21. What goes into an activation record?
- 22. What is a call stack and why do we need one?
- 23. What is the purpose of a namespace?
- 24. How does a namespace differ from a class?
- 25. What is a using declaration?
- 26. Why should you avoid using directives in a header?
- 27. What is namespace std?

## Terms

- activation record
- argument
- argument passing
- call stack
- class scope
- const
- declaration
- definition
- extern
- forward declaration
- function
- function definition
- global scope
- header file
- initializer
- local scope
- namespace
- namespace scope
- nested block
- parameter
- pass-by-const-reference
- pass-by-reference
- pass-by-value
- recursion
- return
- return value
- scope
- statement scope
- technicalities
- undeclared identifier
- using declaration
- using directive

## Exercises

- 1. Modify the calculator program from Chapter 7 to make the input stream an explicit parameter (as shown in §8.5.8). Also give the `Token_stream` constructor and `istream&` parameter so that when we figure out how to make our own `istreams` (e.g., attached to files), we can use the calculator for those.

- 2. Write a function `print0()` that prints a `vector` of `int`s to `cout`. Give it two arguments: a string for “labeling” the output and a `vector`.

- 3. Create a `vector` of Fibonacci numbers and print them using the function from exercise 2. To create the `vector`, write a function, `fibonacci(x,y,n)`, where integers `x` and `y` are ints, `v` is an empty `vector<int>`, and `n` is the number of elements to put into `v`; `v[0]` will be `x` and `v[1]` will be `y`. A Fibonacci number is one that is part of a sequence where each element is the sum of the two previous ones. For example, starting with 1 and 2, we get 1, 2, 3, 6, 9, 15, 24, .... Your `fibonacci()` function should make such a series starting with its `x` and `y` arguments.

- 4. An `int` can hold integers only up to a maximum number. Find an approximation of that maximum number by using `fibonacci()`.

- 5. Write two functions that reverse the order of elements in a `vector<int>`. For example, 1, 3, 5, 7, 9 becomes 9, 7, 5, 3, 1. The first reverse function should produce a new `vector` with the reversed sequence, leaving its original `vector` unchanged. The other reverse function should reverse the elements of its `vector` without using any other vectors (hint: `swap`).

- 6. Write versions of the functions from exercise 5, but with a `vector<string>`.

- 7. Read five names into a `vector<string> name`, then prompt the user for the ages of the people named and store the ages in a `vector<double> age`. Then print out the five (`name[i]`,`age[i]`) pairs. Sort the names (`sort(name.begin(), name.end())`) and print out the (`name[i]`,`age[i]`) pairs. The tricky part here is to get the age `vector` in the correct order to match the sorted `name` `vector`. Hint: Before sorting name, take a copy and use that to make a copy of `age` in the right order after sorting `age`. Then, do that exercise again but allowing an arbitrary number of names.

- 8. Write a simple function `randint()` that produces a pseudo-random number in the range `[0:MAXINT]`. Hint: Knuth, *The Art of Computer Programming, Volume 2*.

- 9. Write a function that – using `randint()` from the previous exercise – computes a pseudo-random integer in the range `[a:b)`: `rand_int_range(int a, int b)`. Note: This function is very useful for writing simple games.

- 10. Write a function that given two `vector<double>`s `price` and `weight` computes a value (an “index”) that is the sum of all `price[i]*weight[i]`. Note that we must have `weight.size()<=price.size()`.
