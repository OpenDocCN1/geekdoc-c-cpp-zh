With structured bindings, you cannot ignore specific elements while decomposing a tuple. If your tuple has three elements, then your structured binding needs three variables.

# tie

If you want to decompose a tuple without structured bindings, you can use the std::tie() utility function, which generates a tuple of references. The following example first creates a tuple consisting of an integer, a string, and a Boolean value. It then creates three variables—an integer, a string, and a Boolean—and writes the values of those variables to the console. The tie(i, str, b) call creates a tuple containing a reference to i, a reference to str, and a reference to b. The assignment operator is used to assign tuple t1 to the result of tie(). Because the result of tie() is a tuple of references, the assignment actually changes the values in the three separate variables, as is shown by the output of the values after the assignment:

```
tuple t1 { 16, "Test=", true };
int i { 0 };
string str;
bool b { false };
printl(before: );
printl(Before: i = {}, str = \"{}\", b = {}*, i, str, b);
tie(i, str, b) = t1;
printl(After: i = {}, str = \"{}\", b = {}*, i, str, b);
```

The result is as follows:

Before: i = 0, str = "", b = false
After: i = 16, str = "Test=", b = true

With tie() you can ignore certain elements that you do not want to be decomposed. Instead of a variable name for the decomposed element, you use the special std::ignore value. For example, the string element of the t1 tuple can be ignored by replacing the tie() statement from the previous example with the following example:

```
tie(i, ignore, b) = t1;
```

# Concatenation

You can use std::tuple_cat() to concatenate two tuples into one. In the following example, the type of t3 is tuple<int, string, bool, double, string>:

```
tuple t1 { 16, "Test=", true };
tuple t2 { 3.14, "string 2's" };
auto t3 ( tuple_cat(t1, t2) );
printl(t3 := {}*, t3);
```

The output is as follows:

t3 = (16, "Test", true, 3.14, "string 2")

# Comparisons

Tuples support all comparison operators. For the comparison operators to work, the element types stored in the tuple should support them as well. Here is an example:

```
tuple t1 { 123, "def=" };
tuple t2 { 123, "abc=" };
if (t1 < t2) { printl("t1 < t2"); }
else { printl("t1 >= t2"); }
```