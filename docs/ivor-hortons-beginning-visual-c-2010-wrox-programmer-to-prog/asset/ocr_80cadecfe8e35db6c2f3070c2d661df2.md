```
// Class data members

private:
    T1 m_Value1;
    T2 m_Value2;

// Rest of the template definition...
);
```

The types of the two class data members shown will be determined by the types you supply for the parameters when you instantiate an object.

The parameters in a class template aren't limited to types. You can also use parameters that require constants or constant expressions to be substituted in the class definition. In our CSamples template, we arbitrarily defined the m_Values array with 100 elements. You could, however, let the user of the template choose the size of the array when the object is instantiated, by defining the template as:

```
template <class T, int Size> class CSamples
{
    private:
        T m_Values[Size];        // Array to store samples
        int m_Free;              // Index of free location in m_Values

    public:
        // Constructor definition to accept an array of samples
        CSamples(const T values[], int count)
        {
            m_Free = count < Size ? count : Size; // Don't exceed the array

            for(int i = 0; i < m_Free; i++)       // Store count number of samples
                m_Values[i] = values[i];
        }

        // Constructor to accept a single sample
        CSamples(const T& value)
        {
            m_Values[0] = value;                  // Store the sample
            m_Free = 1;                           // Next is free
        }

        // Default constructor
        CSamples()
        {
            m_Free = 0;                           // Nothing stored, so first is free
        }

        // Function to add a sample
        int Add(const T& value)
        {
            int OK = m_Free < Size;               // Indicates there is a free place
            if(OK)
```