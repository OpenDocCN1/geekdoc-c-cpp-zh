
specification — it is just CSamples, but it needs to be qualified by the class template type CSamples<T>. You only use the parameter with the class template name preceding the scope resolution operator.

## Creating Objects from a Class Template

When you use a function defined by a function template, the compiler is able to generate the function from the types of the arguments used. The type parameter for the function template is implicitly defined by the specific use of a particular function. Class templates are a little different. To create an object based on a class template, you must always specify the type parameter following the class name in the declaration.

For example, to declare a CSamples<> object to handle samples of type double, you could write the declaration as:

```
CSamples<double> myData(10.0);
```

This defines an object of type CSamples<double> that can store samples of type double, and the object is created with one sample stored with the value 10.0.

## TRY IT OUT Class Templating

You could create an object from the CSamples<> template that stores CBox objects. This will work because the CBox class implements the operator>() function to overload the greater-than operator.

You could exercise the class template with the main() function in the following listing:

```
// Ex8_10.cpp
// Using a class template
#include <iostream>
using std::cout;
using std::endl;

// Put the CBox class definition from Ex8_06.cpp here...

// CSamples class template definition
template <class T> class CSamples
{
public:
    // Constructors
    CSamples(const T values[], int count);
    CSamples(const T& value);
    CSamples() { m_Free = 0; }

    bool Add(const T& value);    // Insert a value
    T Max() const;               // Calculate maximum

private:
    T m_Values[100];             // Array to store samples
    int m_Free;                  // Index of free location in m_Values
};

// Constructor template definition to accept an array of samples
template<class T> CSamples<T>::CSamples(const T values[], int count)
{
    m_Free = count < 100 ? count : 100;    // Don't exceed the array
    for(int i = 0; i < m_Free; i++)       // Store count number of samples
        m_Values[i] = values[i];
}

// Constructor to accept a single sample
template<class T> CSamples<T>::CSamples(const T& value)
{
    m_Values[0] = value;                 // Store the sample
    m_Free = 1;                          // Next is free
}

// Function to add a sample
template<class T> bool CSamples<T>::Add(const T& value)
{
    bool OK = m_Free < 100;              // Indicates there is a free place
    if(OK)
    {
        m_Values[m_Free++] = value;      // OK true, so store the value
        return OK;
    }
}

// Function to obtain maximum sample
template<class T> T CSamples<T>::Max() const
{
    T theMax = m_Free ? m_Values[0] : 0; // Set first sample or 0 as maximum
    for(int i = 1; i < m_Free; i++)       // Check all the samples
        if(m_Values[i] > theMax)
            theMax = m_Values[i];        // Store any larger sample
    return theMax;
}

int main()
{
    CBox boxes[] = {
        CBox(8.0, 5.0, 2.0),      // Create an array of boxes
        CBox(5.0, 4.0, 6.0),      // Initialize the boxes...
        CBox(4.0, 3.0, 3.0)
    };

    // Create the CSamples object to hold CBox objects
    CSamples<CBox> myBoxes(boxes, sizeof boxes / sizeof CBox);

    CBox maxBox = myBoxes.Max();      // Get the biggest box
    cout << endl                      // and output its volume
         << " The biggest box has a volume of "
         << maxBox.Volume() << endl;
    return 0;
}
```

![](img/cd2ccde59e96c04ece6f9813fb59cffa_522_0.png)

You should replace the comment with the CBox class definition from Ex8_06.cpp. You need not worry about the operator>() function that supports comparison of a CBox object with a value of type double, as this example does not need it. With the exception of the default constructor, all the member functions of the template are defined by separate function templates, just to show you a complete example of how it's done.

In main(), you create an array of three CBox objects and then use this array to initialize a CSamples object that can store CBox objects. The declaration of the CSamples object is basically the same as it would be for an ordinary class, but with the addition of the type parameter in angled brackets following the template class name.

The program will generate the following output:

```
The biggest box has a volume of 120
```

Note that when you create an instance of a class template, it does not follow that instances of the function templates for function members will also be created. The compiler will only create instances of templates for member functions that you actually call in your program. In fact, your function templates can even contain coding errors and, as long as you don't call the member function that the template generates, the compiler will not complain. You can test this out with the example. Try introducing a few errors into the template for the Add() member. The program will still compile and run because it doesn't call the Add() function.

You could try modifying the example and perhaps seeing what happens when you instantiate classes by using the template with various other types.

![](img/cd2ccde59e96c04ece6f9813fb59cffa_524_0.png)

## Class Templates with Multiple Parameters

Using multiple type parameters in a class template is a straightforward extension of the example using a single parameter that you have just seen. You can use each of the type parameters wherever you want in the template definition. For example, you could define a class template with two type parameters:

```
template<class T1, class T2>
class CExampleClass
{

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
                m_Values[m_Free++] = value; // OK true, so store the value
        }
        // Function to obtain maximum sample
        T Max() const
        {
        // Set first sample or 0 as maximum
        T theMax = m_Free ? m_Values[0] : 0;
        for(int i = 1; i < m_Free; i++) // Check all the samples
        if(m_Values[i] > theMax)
        theMax = m_Values[i]; // Store any larger sample
        return theMax;
        };
};
```

The value supplied for Size when you create an object will replace the appearance of the parameter throughout the template definition. Now, you can declare the CSamples object from the previous example as:

```
CSamples<CBox, 3> myBoxes(boxes, sizeof boxes/sizeof CBox);
```

Because you can supply any constant expression for the Size parameter, you could also have written this as:

```
CSamples<CBox, sizeof boxes/sizeof CBox>
myBoxes(boxes, sizeof boxes/sizeof CBox);
```

The example is a poor use of a template, though — the original version was much more usable. A consequence of making Size a template parameter is that instances of the template that store the same types of objects but have different size parameter values are totally different classes and cannot be mixed. For instance, an object of type CSamples<double, 10> cannot be used in an expression with an object of type CSamples<double, 20>.

You need to be careful with expressions that involve comparison operators when instantiating templates. Look at this statement:

```
CSamples<@type, x > y ? 10 : 20 > MyType(); // Wrong!
```

This will not compile correctly because the > preceding y in the expression will be interpreted as a right-angled bracket. Instead, you should write this statement as:

```
CSamples<@type, (x > y ? 10 : 20) > MyType(); // OK
```

The parentheses ensure that the expression for the second template argument doesn't get mixed up with the angled brackets.
