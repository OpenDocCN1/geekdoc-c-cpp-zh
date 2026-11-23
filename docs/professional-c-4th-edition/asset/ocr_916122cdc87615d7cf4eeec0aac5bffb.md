# Decompose Tuples

There are two ways in which you can decompose a tuple into its individual elements: structured bindings (C++17) and std::tie().

# Structured Bindings

Structured bindings, introduced in C++17, make it very easy to decompose a tuple into separate variables. For example, the following code defines a tuple consisting of an integer, a string, and a Boolean value, and then uses a structured binding to decompose it into three distinct variables:

```
tuple t1(16, "Test's, true);
auto[i, str, b] = t1;
cout << "Decomposed: i = "
     << i << ", str = \"" << str << "\", b = " << b << endl;
```

With structured bindings, you cannot ignore specific elements while decomposing. If your tuple has three elements, then your structured binding needs three variables. If you want to ignore elements, then you have to use tie(), explained next.

# tie

If you want to decompose a tuple without structured bindings, you can use the std::tie() utility function, which generates a tuple of references. The following example first creates a tuple consisting of an integer, a string, and a Boolean value. It then creates three variables—an integer, a string, and a Boolean—and writes the values of those variables to the console. The tie(i, str, b) call creates a tuple containing a reference to i, a reference to str, and a reference to b. The assignment operator is used to assign tuple to the result of tie(). Because the result of tie() is a tuple of references, the assignment actually changes the values in the three separate variables, as is shown by the output of the values after the assignment.

```
tuple<int, string, bool> t1(16, "Test", true);
int i = 0;
string str;
bool b = false;
cout << "Before: i = " << i << ", str = \"" << str << "\", b = " << b << endl;
tie(i, str, b) = t1;
cout << "After: i = " << i << ", str = \"" << str << "\", b = " << b << endl;
```

The result is as follows:

```
Before: i = 0, str = "", b = 0
After: i = 16, str = "Test", b = 1
```

With tie() you can ignore certain elements that you do not want to be decomposed. Instead of a variable name for the decomposed value, you use the special std::ignore value. Here is the previous example, but now the string element of the tuple is ignored in the call to tie():

```
tuple<int, string, bool> t1(16, "Test", true);
int i = 0;
bool b = false;
```