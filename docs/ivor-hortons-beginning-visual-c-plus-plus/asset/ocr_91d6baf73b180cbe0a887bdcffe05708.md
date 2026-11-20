```
{
  lv = lv <= 0 ? 1.0 : lv;        // Ensure positive
  wv = wv <= 0 ? 1.0 : wv;        // dimensions for
  hv = hv <= 0 ? 1.0 : hv;        // the object

  m_Length = lv > wv ? lv : wv;   // Ensure that
  m_Width = wv < lv ? wv : lv;    // length >= width
  m_Height = hv;
}

// Function to calculate the volume of a box
double Volume() const
{
  return m_Length*m_Width*m_Height;
}

// Function providing the length of a box
double GetLength() const { return m_Length; }

// Function providing the width of a box
double GetWidth() const { return m_Width; }

// Function providing the height of a box
double GetHeight() const { return m_Height; }

private:
  double m_Length;                // Length of a box in inches
  double m_Width;                 // Width of a box in inches
  double m_Height;                // Height of a box in inches
};
```

The constructor is now secure because any dimension that the user of the class tries to set to a negative number or zero will be set to 1 in the constructor. You might also consider displaying a message for a negative or zero dimension because there is obviously an error when this occurs, and arbitrarily and silently setting a dimension to 1 might not be the best solution.

The default copy constructor is satisfactory for our class, because you have no dynamic memory allocation for data members, and the default assignment operator will also work as you would like. The default destructor also works perfectly well in this case, so you do not need to define it. Perhaps now, you should consider what is required to support comparisons of objects of our class.

# Comparing CBox Objects

You should include support for the operators >, >=, ==, <, and <= so that they work with both operands as CBox objects, as well as between a CBox object and a value of type double. You can implement these as ordinary global functions because they don't need to be member functions. You can write the functions that compare the volumes of two CBox objects in terms of the functions that compare the volume of a CBox object with a double value, so let's start with the latter. You can start by repeating the operator>() function that you had before:

```
// Function for testing if a constant is > a CBox object
bool operator>(const double& value, const CBox& aBox)
{
```