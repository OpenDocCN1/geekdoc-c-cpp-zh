
There's still a defect in this operator function. What if you were to write the following statement?

```
motto1 = motto1;
```

Obviously, you wouldn't do anything as stupid as this directly, but it could easily be hidden behind a pointer, as in the following statement:

```
motto1 = *pMessage;
```

If the pointer pMessage points to motto1, you essentially have the preceding assignment statement. In this case, the operator function as it stands will delete the memory for motto1, allocate some more memory based on the length of the string that has already been deleted, and try to copy the old memory, which, by then, could well have been corrupted. You can fix this by checking for identical left and right operands at the beginning of the function, so the definition of the operator=() function would become:

```
// Overloaded assignment operator for CMessage objects
CMessage& operator=(const CMessage& aMess)
{
   if (this != &aMess)                    // Check addresses are not equal
   {
      // Release memory for 1st operand
      delete[] m_pMessage;
      size_t length(strlen(aMess.m_pMessage) + 1);
      m_pMessage = new char[length];

      // Copy 2nd operand string to 1st
      strcpy_s(this->m_pMessage, length, aMess.m_pMessage);
   }
   return *this;                         // Return a reference to 1st operand
}
```

## TRY IT OUT Overloading the Assignment Operator

You can put the full operator=() function implementation in a working example. You'll add a reset() function to the CMessage class that just resets the message to a string of asterisks.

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
   char* m_pMessage;                    // Pointer to object text string
public:
   // Function to display a message
   void showIt() const
   {
      cout << m_pMessage << endl;
   }

   // Function to reset a message to *
   void reset()
   {
      char* temp = m_pMessage;
      while (*temp)
         *(temp++) = '*';
   }

   // Overloaded assignment operator for CMessage objects
   CMessage& operator=(const CMessage& aMess)
   {
      if (this != &aMess) // Check addresses are not equal
      {
         // Release memory for 1st operand
         delete[] m_pMessage;
         size_t length(strlen(aMess.m_pMessage) + 1);
         m_pMessage = new char[length];

         // Copy 2nd operand string to 1st
         strcpy_s(this->m_pMessage, length, aMess.m_pMessage);
      }
      return *this; // Return a reference to 1st operand
   }

   // Constructor definition
   CMessage(const char* text = "Default message")
   {
      size_t length(strlen(text) + 1);
      m_pMessage = new char[length]; // Allocate space for text
      strcpy_s(m_pMessage, length, text); // Copy text to new memory
   }

   // Copy constructor definition
   CMessage(const CMessage& aMess)
   {
      size_t length(strlen(aMess.m_pMessage) + 1);
      m_pMessage = new char[length];
      strcpy_s(m_pMessage, length, aMess.m_pMessage);
   }

   // Destructor to free memory allocated by new
   ~CMessage()
   {
      cout << "Destructor called." << endl; // Just to track what happens
      delete[] m_pMessage; // Free memory assigned to pointer
   }

   int main()
   {
      CMessage motto1 {"The devil takes care of his own."};
      CMessage motto2;
      cout << "motto2 contains:" << endl;
      motto2.showIt();
      motto2 = motto1;      // Use new assignment operator
      cout << "motto2 contains:" << endl;
      motto2.showIt();
      motto1.reset();       // Setting motto1 to * doesn't
                            // affect motto2
      cout << "motto1 now contains." << endl;
      motto1.showIt();
      cout << "motto2 still contains." << endl;
      motto2.showIt();
      return 0;
   }
}
```

You can see from the output that everything works exactly as required, with no linking between the messages of the two objects:

```
motto2 contains:
Default message
motto2 contains:
The devil takes care of his own
motto1 now contains:
********************************
motto2 still contains:
The devil takes care of his own
Destructor called.
Destructor called.
```

So you have another golden rule out of all of this:

> Always implement an assignment operator function if you allocate space dynamically for a data member of a class.

Having implemented the assignment operator, what happens with operations such as +? Well, they don't work unless you implement them. For each form of op= that you want to use with your class objects, you need to write another operator function.

## Overloading the Addition Operator

Let's look at overloading the addition operator for our CBox class. This is interesting because it involves creating and returning a new object. The new object will be the sum (whatever that means) of the CBox objects that are its operands.

So what do we want the sum of two boxes to mean? Well, there are quite a few legitimate possibilities, but we'll keep it simple here. Let's define the sum of two CBox objects as a CBox object that is large enough to contain the other two boxes stacked on top of each other. Ideally, you want to join the boxes by combining their shortest dimensions. Box you can do this by ensuring that the box height is always the smallest dimension. If you make the box length greater than or equal to the width, you can ensure the result of adding two boxes is not larger than it needs to be. A new object that results from addition will have an m_Length member that is the larger of the m_Length members of the operands and an m_Width member derived in a similar way. The m_Height member will be the sum of the m_Height members of the operands, so that the resultant CBox object can contain the other two CBox objects. This isn't necessarily optimal because one or other of the boxes could be rotated about its height axis for a more efficient combination, but it will be sufficient for our purposes. By altering the constructor, we'll also arrange that the length, width, and height of a CBox object are in descending magnitude.

Our version of the addition operation for boxes is easier to explain graphically, so it's illustrated in Figure 8-3.

![](img/a15a882028969bf2beb78a417e3d0eec_384_0.png)

FIGURE 8-3

Because it needs to access the private members of a CBox object, the operator+() function will be a member of the class. The declaration of the function within the class definition will be:

```
CBox operator+(const CBox& aBox) const; // Function adding two CBox objects
```

You define the parameter as a reference to avoid copying of the right argument when the function is called, and you make it a const reference because the function doesn't modify the argument. The parameter must be const to allow a const object to be passed to the function, and the function must be declared as const to allow a const left operand.

The algorithm header defines function templates for max() and min() that return the maximum and minimum of two values respectively. You can use the first of these to define the operator+() function like this:

```
// Function to add two CBox objects
CBox CBox::operator+(const CBox& aBox) const
{
   // New object has larger length and width, and sum of heights
   return CBox(std::max(m_Length, aBox.m_Length),
               std::max(m_Width, aBox.m_Width),
               m_Height + aBox.m_Height);
}
```

You construct a local CBox object from the current object (*this) and the object that is passed as the argument. The return process will make a temporary copy of the local CBox object you create, and the temporary copy is passed back to the calling function, not the local object. The local object is destroyed on return from the function.

## TRY IT OUT Exercising Our Addition Operator

You'll be able to see how the overloaded addition operator in the CBox class works in this example:

```
// Ex06_06.cpp
// Adding CBox objects
#include <iostream> // For stream I/O
#include <algorithm> // For min(), max() and swap()
#include <utility> // For operator templates
using std::cout;
using std::endl;
using namespace std::rel_ops;

class CBox // Class definition at global scope
{
public:
   // Constructor definition
   explicit CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0)
      : m_Length(std::min(lv, wv)), m_Width(std::min(lv, wv)), m_Height(hv)
   {
      // height is <= width
      // We need to ensure the height is <= width is <= length
      if (m_Height > m_Length)
      { // height greater than length, so swap them
         std::swap(m_Height, m_Length);
         std::swap(m_Width, m_Height);
      }
      else if (m_Height > m_Width)
      { // height less than or equal to length but greater than width so swap
         std::swap(m_Height, m_Width);
      }
   }

   // Function to calculate the volume of a box
   double volume() const
   {
      return m_Length * m_Width * m_Height;
   }
}

// Operator function for 'less than' that
