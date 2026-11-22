overloaded when the same function is used for multiple tasks in the same program by varying the argument type and number. Objects with varying internal structure can share the same external interface. Consider the following example:

```
fun(a)
{
    return(sqrt(a));
}
fun(int a, int b)
{
    return(a*b);
}
fun(int a, int b, int c)
{
    int s = (a + b + c) / 2;
    return(sqrt(s * (s - a) * (s - b) * (s - c)));
}
```

Here the same function fun() is used to find the square root of a number, sum of two numbers and area of a triangle with sides a, b and c.

+   5. Message passing: Unlike structured programming where functions can communicate with each other through arguments, in object-oriented programming, objects communicate with each other objects through member methods or member functions. Establishing communication between two objects involves the following steps:
+   (a) Declaring classes
+   (b) Declaring objects of classes
+   (c) Invoking the method through suitable data elements.

+   6. Dynamic binding: Dynamic binding means the code associated with a procedure call is not known until it is executed. It is a way of connecting one program to another that is to be executed whenever it is called. It is associated with polymorphism and inheritance. Polymorphism allows single object to invoke similar functions from different classes. The action taken by the program is different in all the classes. During execution, code matching the object under present reference will be executed. In Fig. 1.10, draw () procedure will be redefined in each class that defines the object. During run-time, code matching the object under current reference will be called.

![](bbox=[0.28, 0.74, 0.72, 0.85])

Fig. 1.10 Illustration of dynamic binding.