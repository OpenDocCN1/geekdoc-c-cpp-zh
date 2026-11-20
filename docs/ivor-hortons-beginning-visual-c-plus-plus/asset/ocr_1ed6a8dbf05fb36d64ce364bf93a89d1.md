```
for(int i = 1; i < len; i++)
if(maximum < x[i])
maximum = x[i];
return maximum;
}
```

Some programmers prefer to use the typename keyword as the class keyword tends to connote a user-defined type, whereas typename is more neutral and, therefore, is more readily understood to imply fundamental types as well as user-defined types. In practice, you'll see both keywords used widely.

Wherever τ appears in the definition of a function template, it is replaced by the specific type argument, such as long, that you supply when you create an instance of the template. If you try this out manually by plugging in long in place of τ in the template, you'll see that this generates a perfectly satisfactory function for calculating the maximum value from an array of type long:

```
long max(long x[], int len)
{
long maximum(x[0]);
for(int i = 1; i < len; i++)
if(maximum < x[i])
maximum = x[i];
return maximum;
}
```

The creation of a particular function instance is referred to as instantiation.

Each time you use the function max() in your program, the compiler checks to see if a function corresponding to the type of arguments that you have used in the function call already exists. If the function required does not exist, the compiler creates one by substituting the argument type that you have used in your function call in place of the parameter τ throughout the source code in the corresponding template definition. You could exercise the template for max() function with the same main() function that you used in the previous example.

# TRY IT OUT Using a Function Template

Here's a version of the previous example modified to use a template for the max() function:

![](bbox=[0.095, 0.735, 0.185, 0.795])

```
// Ex6_08.cpp
// Using Function templates

#include <iostream>
using std::cout;
using std::endl;

// Template function to compute the maximum element of an array
template<typename T> T max(T x[], int len)
{
T maximum(x[0]);
for(int i = 1; i < len; i++)
if(maximum < x[i])
```