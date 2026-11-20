After copying the current object, you increment it using the prefix ++ operator for the class. You then return the original, unincremented copy of the current object; it is this value that will be used in the expression in which the operator appears. Specifying the return value as const prevents expressions such as data+++ from compiling.

# Overloading the Function Call Operator

The function call operator is (), so the function overload for this is operator()(). An object of a class that overloads the function call operator is referred to as a function object or functor because you can use the object name as though it is the name of a function. Let’s look at a simple example. Here’s a class that overloads the function call operator:

```
class Area
{
public:
	int operator()(int length, int width) { return length*width; }
};
```

The operator function in this class calculates an area as the product of its integer arguments. To use this operator function, you just need to create an object of type Area, for example:

```
Area area;
int pitchLength(100), pitchWidth(50); // Create function object
int pitchArea = area(pitchLength, pitchWidth); // Execute function call overload
```

The first statement creates the area object that is used in the third statement to call the function call operator for the object. This returns the area of a football pitch, in this case.

Of course, you can pass a function object to another function, just as you would any other object. Look at this function:

```
void printArea(int length, int width, Area& area)
{
	cout << "Area is " << area(length, width);
}
```

Here is a statement that uses this function:

```
printArea(20, 35, Area());
```

This statement calls the printArea() function with the first two arguments specifying the length and width of a rectangle. The third argument calls the default constructor to create an Area object that is used in the function to calculate an area. Thus, a function object provides you with a way of passing a function as an argument to another function that is simpler and easier to work with than using pointers to functions.