search-and-replace operation in a word processor. For example, the first time the compiler encounters `Print<float>` in the calling code, it generates a new function by substituting `float` for every occurrence of `SomeType` in the function template:

```
void Print(SomeType val)
{
    cout << "***Debug" << endl;
    cout << " Value is " << val << endl;
}
```

Here is the syntax template for a call to a template function:

# TemplateFunctionCall

![](bbox=[0.21, 0.31, 0.67, 0.36])

As you can see, the template argument list in angle brackets is optional. In fact, most programmers omit it. In that case, the compiler is said to deduce the template argument(s) by examining the function argument list.

For example, our earlier example of calling code using explicit template arguments would more likely be written as follows:

```
Print(sum);      // Implicit: Print<int>(sum)
Print(initial);  // Implicit: Print<char>(initial)
Print(angle);    // Implicit: Print<float>(angle)
```

In this code, when the compiler encounters `Print(sum)`, it looks at the data type of the function argument `sum` (which is `int`) and deduces that the template argument must be `int`. Therefore, the function call is to the `Print<int>` specialization of the template.

In some situations, however, the compiler cannot deduce the proper specialization of a function. For example, if the parameter is an object of a polymorphic class, the compiler doesn't know which subclass will be passed to the function at run time. Keep in mind that the compiler must be able to do all of the work to instantiate a generic function at compile time. If it can't deduce the specialization from the code, you must specify the type explicitly.

+   - 16.2.1 Write a function template for a value-returning function Thrice that receives a parameter of any simple type and returns three times that value. (p. 843)
+   - 16.2.2 Write calling code that calls Thrice from Question 16.2.1 two times, once with an integer argument and once with a floating-point argument. (pp. 843–844)
+   - 16.2.3 What is a generic algorithm? (p. 842)
+   - 16.2.4 What is function overloading? (p. 842)
+   - 16.2.5 How does function overloading benefit the programmer? (p. 843)
+   - 16.2.6 How can function overloading be improved when the function body performs the same operations over many types? (p. 843)