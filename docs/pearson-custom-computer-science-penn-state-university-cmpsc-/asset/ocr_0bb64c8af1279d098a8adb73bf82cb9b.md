# Constant Reference Parameters

Sometimes structures can be quite large. Passing large structures by value can decrease a program’s performance because a copy of the structure has to be created. When a structure is passed by reference, however, it isn’t copied. A reference that points to the original argument is passed instead. So, it’s often preferable to pass large objects such as structures by reference.

Of course, the disadvantage of passing an object by reference is that the function has access to the original argument. It can potentially alter the argument’s value. This can be prevented, however, by passing the argument as a constant reference. The showItem function from Program 6 is shown here, modified to use a constant reference parameter.

```
void showItem(const InventoryItem &p)
{
    cout << fixed << showpoint << setprecision(2);
    cout << "Part Number: " << p.partNum << endl;
    cout << "Description: " << p.description << endl;
    cout << "Units on Hand: " << p.onHand << endl;
    cout << "Price: $" << p.price << endl;
}
```

This version of the function is more efficient than the original version because the amount of time and memory consumed in the function call is reduced. Because the parameter is defined as a constant, the function cannot accidentally corrupt the value of the argument.

The prototype for this version of the function follows.

```
void showItem(const InventoryItem &);
```

![](bbox=[0.13, 0.52, 0.2, 0.58])

# Returning a Structure from a Function

# -CONCEPT: A function may return a structure.

Just as functions can be written to return an int, long, double, or other data type, they can also be designed to return a structure. Recall the following structure declaration from Program 2:

```
struct Circle
{
    double radius;
    double diameter;
    double area;
};
```

A function, such as the following, could be written to return a variable of the Circle data type:

```
Circle getCircleData()
{
    Circle temp;     // Temporary Circle structure
    temp.radius = 10.0;     // Store the radius
    temp.diameter = 20.0;   // Store the diameter
```