# # Structures as Function Arguments

**CONCEPT:** Structure variables may be passed as arguments to functions.

Like other variables, the individual members of a structure variable may be used as function arguments. For example, assume the following structure declaration exists in a program:

```
struct Rectangle
{
    double length;
    double width;
    double area;
};
```

Let's say the following function definition exists in the same program:

```
double multiply(double x, double y)
{
    return x * y;
}
```

Assuming that box is a variable of the Rectangle structure type, the following function call will pass box.length into x and box.width into y. The return value will be stored in box.area.

```
box.area = multiply(box.length, box.width);
```

Sometimes it's more convenient to pass an entire structure variable into a function instead of individual members. For example, the following function definition uses a Rectangle structure variable as its parameter:

```
void showRect(Rectangle r)
{
    cout << r.length << endl;
    cout << r.width << endl;
    cout << r.area << endl;
}
```

The following function call passes the box variable into r:

```
showRect(box);
```

Inside the function showRect, r's members contain a copy of box's members. This is illustrated in Figure 3.

Once the function is called, r.length contains a copy of box.length, r.width contains a copy of box.width, and r.area contains a copy of box.area.

Structures, like all variables, are normally passed by value into a function. If a function is to access the members of the original argument, a reference variable may be used as the parameter. Program 6 uses two functions that accept structures as arguments. Arguments are passed to the getItem function by reference and to the showItem function by value.