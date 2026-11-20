# TRY IT OUT Supplying a Default Constructor

Let's add our version of the default constructor to the last example, along with the declaration for box2, plus the original assignments for the data members of box2. You must enlarge the default constructor just enough to show that it is called. Here is the next version of the program:

![](bbox=[0.1, 0.21, 0.14, 0.26])

```
// Ex7_05.cpp
// Supplying and using a default constructor
#include <iostream>
using std::cout;
using std::endl;

class CBox                                         // Class definition at global scope
{
   public:
   double m_Length;                                 // Length of a box in inches
   double m_Width;                                  // Width of a box in inches
   double m_Height;                                 // Height of a box in inches

   // Constructor definition
   CBox(double lv, double bv, double hv)
   {
      cout << endl << "Constructor called.";       // Set values of
      m_Length = lv;                                 // data members
      m_Width = bv;
      m_Height = hv;
   }

   // Default constructor definition
   CBox()
   {
      cout << endl << "Default constructor called.";
   }

   // Function to calculate the volume of a box
   double Volume()
   {
      return m_Length*m_Width*m_Height;
   }
};

int main()
{
   CBox box1(78.0, 24.0, 18.0);                     // Declare and initialize box1
   CBox box2;                                       // Declare box2 - no initial values
   CBox cigarBox(8.0, 5.0, 1.0);                    // Declare and initialize cigarBox

   double boxVolume(0.0);                           // Stores the volume of a box

   boxVolume = box1.Volume();                       // Calculate volume of box1
   cout << endl
      << "Volume of box1 = " << boxVolume;

   box2.m_Height = box1.m_Height - 10;              // Define box2
   box2.m_length = box1.m_Length / 2.0;             // members in
```