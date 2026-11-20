```
```cpp
// compares volumes of CBox objects.
bool operator<(const CBox& aBox) const
{
   return this->volume() < aBox.volume();
}
```
```

```
```cpp
// 'Less than' operator function to compare a CBox object volume with a constant
bool operator<(const double value) const
{
   return this->volume() < value;
}
```
```

```
```cpp
// 'Greater than' function to compare a CBox object volume with a constant
bool operator>(const double value) const
{
   return this->volume() > value;
}
```
```

```
```cpp
// Overloaded equality operator
bool operator==(const CBox& aBox) const
{
   return this->volume() == aBox.volume();
}
```
```

```
```cpp
// Function to add two CBox objects
CBox operator+(const CBox& aBox) const
{
   // New object has larger length & width, and sum of heights
   return CBox(std::max(m_Length, aBox.m_Length),
               std::max(m_Width, aBox.m_Width),
               m_Height + aBox.m_Height);
}
```
```

```
```cpp
// Function to show the dimensions of a box
void showBox() const
{
   cout << m_Length << "  " << m_Width << "  " << m_Height << endl;
}
```
```

```
```cpp
private:
   double m_Length;         // Length of a box in inches
   double m_Width;          // Width of a box in inches
   double m_Height;         // Height of a box in inches
};
```
```

```
```cpp
// Function comparing with a constant
inline bool operator>(const double value, const CBox& aBox)
{
   return value > aBox.volume();
}
```
```

```
```cpp
int main()
{
   CBox smallBox {4.0, 2.0, 1.0};
   CBox mediumBox {10.0, 4.0, 2.0};
   CBox aBox;
   CBox bBox;
   cout << "smallBox dimensions are ";
```
```