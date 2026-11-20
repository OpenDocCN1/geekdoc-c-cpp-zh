
})

```cpp
// Operator function for 'greater than' which
// compares volumes of CBox objects.
bool operator>(const CBox& aBox) const
{
  return this->Volume() > aBox.Volume();
}
```

```cpp
// Function to compare a CBox object with a constant
bool operator>(const double& value) const
{
  return Volume() > value;
}
```

```cpp
// Function to add two CBox objects
CBox operator+(const CBox& aBox) const
{
  // New object has larger length & width, and sum of heights
  return CBox(m_Length > aBox.m_Length ? m_Length : aBox.m_Length,
              m_Width > aBox.m_Width ? m_Width : aBox.m_Width,
              m_Height + aBox.m_Height);
}
```

```cpp
// Function to show the dimensions of a box
void ShowBox() const
{
  cout << m_Length << " " << m_Width << " " << m_Height << endl;
}
```

```cpp
private:
  double m_Length;        // Length of a box in inches
  double m_Width;         // Width of a box in inches
  double m_Height;        // Height of a box in inches
};
```

```cpp
bool operator>(const double& value, const CBox& aBox); // Function prototype

int main()
{
  CBox smallBox(4.0, 2.0, 1.0);
  CBox mediumBox(10.0, 4.0, 2.0);
  CBox aBox;
  CBox bBox;

  aBox = smallBox + mediumBox;
  cout << "aBox dimensions are ";
  aBox.ShowBox();

  bBox = aBox + smallBox + mediumBox;
  cout << "bBox dimensions are ";
  bBox.ShowBox();

  return 0;
}
```

```cpp
}
// Function comparing a constant with a CBox object
bool operator>(const double& value, const CBox& aBox)
{
    return value > aBox.Volume();
}
```

You'll be using the CBox class definition again a few pages down the road in this chapter, so make a note that you'll want to return to this point in the book.

## How It Works

In this example, I have changed the CBox class members a little. I have deleted the destructor because it isn't necessary for this class, and I have modified the constructor to ensure that the m_Length member isn't less than the m_Width member. Knowing that the length of a box is always at least as big as the width makes the add operation a bit easier. I've also added the ShowBox() function to output the dimensions of a CBox object. Using this, we'll be able to verify that our overloaded add operation is working as we expect.

The output from this program is:

```
aBox dimensions are 10 4 3
bBox dimensions are 10 4 6
```

This seems to be consistent with the notion of adding CBox objects that we have defined, and, as you can see, the function also works with multiple add operations in an expression. For the computation of bBox, the overloaded addition operator will be called twice.

You could equally well have implemented the add operation for the class as a friend function. Its prototype would then be this:

```
friend CBox operator+(const CBox& aBox, const CBox& bBox);
```

The process for producing the result would be much the same, except that you'd need to use the direct member selection operator to obtain the members for both arguments to the function. It would work just as well as the first version of the operator function.

## Overloading the Increment and Decrement Operators

I'll briefly introduce the mechanism for overloading the increment and decrement operators in a class because they have some special characteristics that make them different from other unary operators. You need a way to deal with the fact that the ++ and -- operators come in a prefix and postfix form, and the effect is different depending on whether the operator is applied in its prefix or postfix form. In native C++, the overloaded operator is different for the prefix and postfix forms of the increment and decrement operators. Here's how they would be defined in a class with the name Length, for example:

```cpp
class Length
{
private:
    double len;             // Length value for the class
public:
    Length& operator++();   // Prefix increment operator
    const Length operator++(int); // Postfix increment operator
    Length& operator--();   // Prefix decrement operator
    const Length operator--(int); // Postfix decrement operator
    // rest of the class...
}
```

This simple class assumes a length is stored just as a value of type double. You would probably, in reality, make a length class more sophisticated than this, but it will serve to illustrate how you overload the increment and decrement operators.

The primary way the prefix and postfix forms of the overloaded operators are differentiated is by the parameter list; for the prefix form, there are no parameters, and for the postfix form, there is a parameter of type int. The parameter in the postfix operator function is only to distinguish it from the prefix form and is otherwise unused in the function implementation.

The prefix increment and decrement operators increment or decrement the operand before its value is used in an expression, so you just return a reference to the current object after it has been incremented or decremented. Here's how an implementation of the prefix operator++() function would look for the Length class:

```cpp
Length& Length::operator++()
{
    ++this->len;
    return *this;
}
```

With the postfix forms, the operand is incremented after its current value is used in an expression. This is achieved by creating a new object that is a copy of the current object before incrementing the current object and returning the copy after the current object has been modified. Here's how you might implement the function to overload the postfix ++ operator for the Length class:

```cpp
const Length Length::operator++(int)
{
    Length length = *this;   // Copy the current object
    ++*this;                 // Increment the current object
    return length;           // Return the original copy
}
```

After copying the current object, you increment it using the prefix ++ operator for the class. You then return the original, unincremented copy of the current object; it is this value that will be used in the expression in which the operator appears. Specifying the return value as const prevents expressions such as data+++ from compiling.

## Overloading the Function Call Operator

The function call operator is (), so the function overload for this is operator()(). An object of a class that overloads the function call operator is referred to as a function object or functor because you can use the object name as though it is the name of a function. Let’s look at a simple example.

```cpp
class Area
{
    public:
    int operator()(int length, int width) { return length*width; }
};
```

The operator function in this class calculates an area as the product of its integer arguments. To use this operator function, you just need to create an object of type Area, for example:

```cpp
Area area;
int pitchLength(100), pitchWidth(50);
int pitchArea = area(pitchLength, pitchWidth); // Execute function call overload
```

The first statement creates the area object that is used in the third statement to call the function call operator for the object. This returns the area of a football pitch, in this case.

Of course, you can pass a function object to another function, just as you would any other object. Look at this function:

```cpp
void printArea(int length, int width, Area& area)
{
    cout << "Area is " << area(length, width);
}
```

Here is a statement that uses this function:

```cpp
printArea(20, 35, Area());
```

This statement calls the printArea() function with the first two arguments specifying the length and width of a rectangle. The third argument calls the default constructor to create an Area object that is used in a function to calculate an area. Thus, a function object provides you with a way of passing a function as an argument to another function that is simpler and easier to work with than using pointers to functions.

Classes that define function objects typically do not need data members and do not have a constructor defined, so there is minimal overhead in creating and using function objects. Function object classes are also usually defined as templates because this makes them very flexible, as you’ll see later in this chapter.

## THE OBJECT COPYING PROBLEM

Copying is implicit in passing arguments by value to a function. This is not a problem when the argument is of a fundamental type, but for arguments that are objects of a class type, it can be. The overhead arising from the copy operation for an object can be considerable, especially when the object owns memory that was allocated dynamically. Copying an object is achieved by calling the class copy constructor, so the efficiency of this class function is critical to execution performance. As you have seen with the CMessage class, the assignment operator also involves copying an object. However, there can be circumstances where such copy operators are not really necessary, and if you can find a way to avoid them in such situations, execution time may be substantially reduced. Rvalue reference parameters are the key to making this possible.

## Avoiding Unnecessary Copy Operations

A modified version of the CMessage class from Ex8_05.cpp will provide a basis for seeing how this works. Here’s a version of the class that implements the addition operator:

![](img/cd2ccde59e96c04ece6f9813fb59cffa_507_0.png)

```cpp
class CMessage
{
private:
   char* pmessage;        // Pointer to object text string
public:
   // Function to display a message
   void ShowIt() const
   {
      cout << endl << pmessage;
   }

// Overloaded addition operator
CMessage operator+(const CMessage& aMess) const
{
   cout << "Add operator function called." << endl;
   size_t len = strlen(pmessage) + strlen(aMess.pmessage) + 1;
   pmessage = new char[len];
   strcpy_s(pmessage, len, pmessage);
   strcat_s(pmessage, len, aMess.pmessage);
   return pmessage;
}

// Overloaded assignment operator for CMessage objects
CMessage& operator=(const CMessage& aMess)
```
