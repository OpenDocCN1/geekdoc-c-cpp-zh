1.36 How do you denote a comment line and a comment paragraph?
1.37 Reformat the following program according to the programming style and documentation guidelines.

```cpp
#include <iostream>
using namespace std;
int main()
{
cout << "2 + 3 = " <<2+3;
return 0;
}
```

# 1.9 Programming Errors

Programming errors can be categorized into three types: syntax errors, runtime errors, and logic errors.

Programming errors are unavoidable, even for experienced programmers. Errors can be categorized into three types: syntax errors, runtime errors, and logic errors.

# 1.9.1 Syntax Errors

Errors that are detected by the compiler are called syntax errors or compile errors. Syntax errors result from errors in code construction, such as mistyping a keyword, omitting necessary punctuation, or using an opening brace without a corresponding closing brace. These errors are usually easy to detect, because the compiler tells you where they are and what caused them. For example, the following program in Listing 1.4 has a syntax error.

# LISTING 1.4 ShowSyntaxErrors.cpp

```
```cpp
1 #include <iostream>
2 using namespace std
3
4 int main()
5 {
6 cout << "Programming is fun << endl;
7
8 return 0;
9 }
```
```

When you compile this program using Visual C++, it displays the following errors:

![](bbox=[0.1, 0.75, 0.75, 0.81])

Three errors are reported, but the program actually has two errors. First, the semicolon (;) is missing at the end of line 2. Second, the string Programming is fun should be closed with a closing quotation mark in line 6.

Since a single error will often display many lines of compile errors, it is a good practice to fix errors from the top line and work downward. Fixing errors that occur earlier in the program may also fix additional errors that occur later.