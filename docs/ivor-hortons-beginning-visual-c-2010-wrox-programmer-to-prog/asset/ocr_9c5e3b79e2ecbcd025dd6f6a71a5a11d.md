```
```cpp
using std::endl;

class CBox                             // Class definition at global scope
{
   public:
   // Constructor definition using an initialization list
   explicit CBox(double lv = 1.0, double bv = 1.0, double hv = 1.0):
      m_Length(lv), m_Width(bv), m_Height(hv)
   {
      cout << endl << "Constructor called.";
   }

   // Function to calculate the volume of a box
   double Volume()
   {
      return m_Length*m_Width*m_Height;
   }

   private:
   double m_Length;                     // Length of a box in inches
   double m_Width;                      // Width of a box in inches
   double m_Height;                     // Height of a box in inches
};

int main()
{
   CBox match(2.2, 1.1, 0.5);           // Declare match box
   CBox box2;                           // Declare box2 - no initial values

   cout << endl
      << "Volume of match = "
      << match.Volume();

   // Uncomment the following line to get an error
   // box2.m_Length = 4.0;

   cout << endl
      << "Volume of box2 = "
      << box2.Volume();

   cout << endl;
   return 0;
}
```
```

# How It Works

The CBox constructor is now explicit to prevent unwanted implicit conversions. The definition of the CBox class now has two sections. The first is the public section containing the constructor and the member function Volume(). The second section is specified as private and contains the data members. Now, the data members can only be accessed by the member functions of the class. You don't have to modify any of the member functions — they can access all the data members of the class, anyway. If you uncomment the statement in the function main() that assigns a value to the m_Length member