![](bbox=[0.39, 0.09, 0.61, 0.23])

There are two major ways of passing arguments to and from subprograms. C++ supports both mechanisms. Some languages, such as Java, support just one.

C++ reference parameters employ a mechanism called pass by address or pass by location, in which a memory address is passed to the function. Another name for this technique is pass by reference, so called because the function can refer directly to the caller's variable that is specified in the argument list.

C++ value parameters are an example of the pass by value mechanism. The function receives a copy of the value of the caller's argument. Passing by value can be less efficient than passing by address because the value of an argument may occupy many memory locations (as we see in Chapter 11), whereas an address usually occupies only a single location. For the simple data types **int, char, bool, and float**, the efficiency of either mechanism is about the same. Java supports only pass by value, although many of its data types are represented by an address that references the actual information, so in practice it passes arguments with efficiency comparable to C++.

A third method of passing arguments is called pass by name. With this mechanism, the argument is passed to the function as a character string that must be interpreted by special run-time support software called a thunk. Passing by name is less efficient than the other two argument-passing mechanisms. It is supported by the older ALGOL and LISP programming languages, but not by C++. More recently, a research language called Haskell has implemented a variation of pass by name, called pass by need, which remembers the interpretation of the string between calls so that subsequent calls can be more efficient.

There are two different ways of matching arguments with parameters, although C++ supports only one of them. Most programming languages (C++ among them) match arguments and parameters based on their relative positions in the argument and parameter lists. This technique is called positional matching, relative matching, or implicit matching. A few languages, such as Ada, also support explicit or named matching. In explicit matching, the argument list specifies the name of the parameter to be associated with each argument. Explicit matching allows arguments to be written in any order in the function call. The real advantage is that each call documents precisely which values are being passed to which parameters.

# Using Expressions with Parameters

Only a variable should be passed as an argument to a reference parameter because a function can assign a new value to the argument.5 (In contrast, an arbitrarily complicated expression can be passed to a value parameter.) Suppose that we have a function with the following heading:

```
void DoThis(float val, int& count) // Value parameter
// Reference parameter
```