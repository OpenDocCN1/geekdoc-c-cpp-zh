# ## TRY IT OUT Using a Class Template

You could create an object from a slightly extended version of the CSamples<> template to store CBox objects. This will work because the CBox class implements the operator<() function to overload the greater-than operator. You could exercise the class template with the main() function in the following code:

```
// Ex8_10.cpp
// Using a class template
#include <iostream>
#include <utility>
#include <algorithm>    // For operator overload templates
// For max(), swap() used in CBox
using std::cout;
using std::endl;
using namespace std::rel_ops;

// Put the CBox class definition from Ex8_06.cpp here...
```

```
// CSamples class template definition
template<typename T> class CSamples
{
public:
    // Constructors
    CSamples(const T values[], int count);
    CSamples(const T& value);
    CSamples(T&& value);
    CSamples() = default;

    bool add(const T& value);     // Insert a value
    bool add(T&& value);          // Insert a value with move semantics
    T max() const;              // Calculate maximum

private:
    static const size_t maxSamples {100}; // Maximum number of samples
    T m_Values[maxSamples];     // Array to store samples
    int m_Next {};              // Index of free location in m_Values
};
```

```
// Constructor template definition to accept an array of samples
template<typename T> CSamples<T>::CSamples(const T values[], int count)
{
    m_Next = count < maxSamples ? count : maxSamples;    // Don't exceed the array
    for(int i {} ; i < m_Next; ++i)        // Store count of samples
        m_Values[i] = values[i];
}
```

```
// Constructor to accept a single sample
template<typename T> CSamples<T>::CSamples(const T& value)
{
    m_Values[0] = value;        // Store the sample
    m_Next = 1;                 // Next is free
}
```

```
// Constructor to accept a temporary sample
template<typename T> CSamples<T>::CSamples(T&& value)
```