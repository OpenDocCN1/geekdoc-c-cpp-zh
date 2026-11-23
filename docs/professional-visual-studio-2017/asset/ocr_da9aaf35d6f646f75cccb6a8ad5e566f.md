```
{
    throw new ArgumentNullException(nameof(value));
}
name = value;
```

With your cursor on the value parameter, the option to Use ‘throw’ expression appears in the list of possible refactorings. When you hover your mouse over that option, an interface similar to Figure 8-20 appears.

![](bbox=[0.11, 0.27, 0.88, 0.52])

# FIGURE 8-20

The suggested change is to use the null coalescing operator to either assign value to name or, in the case where value is null, throw an exception. In other words, the result is the same, but the number of lines of code has decreased.

# Generate Method Stub

As you write code, you may realize that you need to call a method that you haven’t written yet. For example, the following snippet illustrates a new method that you need to generate at some later stage:

# VB

```
Private Sub MethodA()
    Dim InputA As String
    Dim InputB As Double
    Dim OutputC As Integer = NewMethodIJustThoughtOf(InputA,
    InputB)
```