
Obviously, you wouldn't do anything as stupid as this directly, but it could easily be hidden behind a pointer, for instance, as in the following statement,

```
motto1 = *pMess;
```

If the pointer `pMess` points to `motto1`, you essentially have the preceding assignment statement. In this case, the operator function as it stands would delete the memory for `motto1`, allocate some more memory based on the length of the string that had already been deleted, and try to copy the old memory, which, by then, could well have been corrupted. You can fix this with a check for identical left and right operands at the beginning of the function, so now, the definition of the `operator=()` function would become this:

```
// Overloaded assignment operator for CMessage objects
CMessage& operator=(const CMessage& aMess)
{
    if(this == &aMess)       // Check addresses, if equal
        return *this;        // return the 1st operand

    // Return memory for 1st operand
    delete[] pmessage;
    pmessage = new char[strlen(aMess.pmessage) + 1];

    // Copy 2nd operand string to 1st
    strcpy_s(this->pmessage, strlen(aMess.pmessage)+1, aMess.pmessage);

    // Return a reference to 1st operand
    return *this;
}
```

This code assumes that the function definition appears within the class definition.

## TRY IT OUT Overloading the Assignment Operator

Let's put this together in a working example. We'll add a function, called `Reset()`, to the class at the same time. This just resets the message to a string of asterisks.

```
// Ex8_05.cpp
// Overloaded assignment operator working well
#include <iostream>
#include <cstring>
using std::cout;
using std::endl;

class CMessage
{
   private:
   char* pmessage;          // Pointer to object text string
   public:
   // Function to display a message
   void ShowIt() const
   {
      cout << endl << pmessage;
   }

// Function to reset a message to *
void Reset()
{
    char* temp = pmessage;
    while(*temp)
    *(temp++) = '*';
}

// Overloaded assignment operator for CMessage objects
CMessage& operator=(const CMessage& aMess)
{
    if(this == &aMess) // Check addresses, if equal
        return *this; // return the 1st operand

    // Release memory for 1st operand
    delete[] pmessage;
    pmessage = new char[strlen(aMess.pmessage) + 1];

    // Copy 2nd operand string to 1st
    strcpy_s(this->pmessage, strlen(aMess.pmessage) + 1, aMess.pmessage);

    // Return a reference to 1st operand
    return *this;
}

// Constructor definition
CMessage(const char* text = "Default message")
{
    pmessage = new char[strlen(text) + 1]; // Allocate space for text
    strcpy_s(pmessage, strlen(text)+1, text); // Copy text to new memory
}

// Copy constructor definition
CMessage(const CMessage& aMess)
{
    size_t len = strlen(aMess.pmessage)+1;
    pmessage = new char[len];
    strcpy_s(pmessage, len, aMess.pmessage);
}

// Destructor to free memory allocated by new
~CMessage()
{
    cout << "Destructor called. " // Just to track what happens
    << endl;
    delete[] pmessage; // Free memory assigned to pointer
}
};

int main()
{
    CMessage motto1("The devil takes care of his own");
    CMessage motto2;

    cout << "motto2 contains - ";
    motto2.ShowIt();
    cout << endl;

    motto2 = motto1;      // Use new assignment operator
    cout << "motto2 contains - ";
    motto2.ShowIt();
    cout << endl;

    motto1.Reset();       // Setting motto1 to * doesn't
                          // affect motto2
    cout << "motto1 now contains - ";
    motto1.ShowIt();
    cout << endl;

    cout << "motto2 still contains - ";
    motto2.ShowIt();
    cout << endl;

    return 0;
}
```

You can see from the output of this program that everything works exactly as required, with no linking between the messages of the two objects, except where you explicitly set them equal:

```
motto2 contains -
Default message -
motto2 contains -
The devil takes care of his own
motto1 contains -
****************************************
motto2 still contains -
The devil takes care of his own
Destructor called.
Destructor called.
```

So let's have another golden rule out of all of this:

- Always implement an assignment operator if you allocate space dynamically for a data member of a class.

Having implemented the assignment operator, what happens with operations such as += ? Well, they don't work unless you implement them. For each form of op= that you want to use with your class objects, you need to write another operator function.

## Overloading the Addition Operator

Let's look at overloading the addition operator for our CBox class. This is interesting because it involves creating and returning a new object. The new object will be the sum (whatever you define that to mean) of the two CBox objects that are its operands.

So what do we want the sum of two boxes to mean? Well, there are quite a few legitimate possibilities, but we'll keep it simple here. Let's define the sum of two CBox objects as a CBox object that is large enough to contain the other two boxes stacked on top of each other. You can do this by making the new object have an m_Length member that is the larger of the m_Length members of the objects being added, and an m_Width member derived in a similar way. The m_Height member will be the sum of the m_Height members of the two operand objects, so that the resultant CBox object can contain the other two CBox objects. This isn't necessarily an optimal solution, but it will be sufficient for our purposes. By altering the constructor, we'll also arrange that the m_Length member of a CBox object is always greater than or equal to the m_Width member.

Our version of the addition operation for boxes is easier to explain graphically, so it's illustrated in Figure 8-4.

![](img/285328c3dc38864544b261ce1963585c_501_0.png)

Because you need to get at the members of a CBox object directly, you will make the operator+() a member function. The declaration of the function member within the class definition will be this:

```
CBox operator+(const CBox& aBox) const; // Function adding two CBox objects
```

You define the parameter as a reference to avoid unnecessary copying of the right argument when the function is called, and you make it a const reference because the function does not modify the argument. If you don't declare the parameter as a const reference, the compiler will not allow a const object to be passed to the function, so it would then not be possible for the right operand of + to be a const CBox object. You also declare the function as const as it doesn't change the object for which it is called. Without this, the left operand of + could not be a const CBox object.

The operator+() function definition would now be as follows:

```
// Function to add two CBox objects
CBox CBox::operator+(const CBox& aBox) const
{
  // New object has larger length and width, and sum of heights
  return CBox(m_Length > aBox.m_Length ? m_Length : aBox.m_Length,
              m_Width > aBox.m_Width ? m_Width : aBox.m_Width,
              m_Height + aBox.m_Height);
}
```

You construct a local CBox object from the current object (*this) and the object that is passed as the argument, aBox. Remember that the return process will make a temporary copy of the local object and that is what is passed back to the calling function, not the local object, which is discarded on return from the function.

## TRY IT OUT Exercising Our Addition Operator

You'll be able to see how the overloaded addition operator in the CBox class works in this example:

```
// Ex8_06.cpp
// Adding CBox objects
#include <iostream> // For stream I/O
using std::cout;
using std::endl;

class CBox
{
public:
  // Constructor definition
  // explicit CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0): m_Height(hv)
  {
    m_Length = lv > wv ? lv : wv; // Ensure that
    m_Width = wv < lv ? wv : lv; // length >= width
  }

  // Function to calculate the volume of a box
  double Volume() const
  {
    return m_Length*m_Width*m_Height;
  }
```
