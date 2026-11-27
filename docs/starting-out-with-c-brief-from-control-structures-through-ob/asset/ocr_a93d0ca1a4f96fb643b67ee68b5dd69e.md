Although C++ gives you freedom in arranging class member declarations, you should adopt a consistent standard. Most programmers choose to group member declarations of the same access specification together.

> NOTE: Notice in our example that the first character of the class name is written in uppercase. This is not required, but serves as a visual reminder that the class name is not a variable name.

# # Defining Member Functions

The Rectangle class declaration contains declarations or prototypes for five member functions: setWidth, setLength, getWidth, getLength, and getArea. The definitions of these functions are written outside the class declaration:

```
```cpp
//************************************************************
// setWidth assigns its argument to the private member width. *
//************************************************************
void Rectangle::setWidth(double w)
{
   width = w;
}
```
```

```
```cpp
//************************************************************
// setLength assigns its argument to the private member length. *
//************************************************************
void Rectangle::setLength(double len)
{
   length = len;
}
```
```

```
```cpp
//************************************************************
// getWidth returns the value in the private member width. *
//************************************************************
double Rectangle::getWidth() const
{
   return width;
}
```
```

```
```cpp
//************************************************************
// getLength returns the value in the private member length. *
//************************************************************
double Rectangle::getLength() const
{
   return length;
}
```
```