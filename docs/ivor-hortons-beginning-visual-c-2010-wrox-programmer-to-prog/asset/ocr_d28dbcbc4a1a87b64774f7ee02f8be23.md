```
cout << endl << "CBox copy constructor called";
    m_Length = initB.m_Length;
    m_Width = initB.m_Width;
    m_Height = initB.m_Height;
}

// CBox destructor - just to track calls
~CBox()
{
    cout << "CBox destructor called" << endl; )

protected:
    double m_Length;
    double m_Width;
    double m_Height;
};
```

Also recall that the copy constructor must have its parameter specified as a reference to avoid an infinite number of calls to itself, which would otherwise result from the need to copy an argument that is transferred by value. When the copy constructor in our example is invoked, it outputs a message to the screen, so you'll be able to see from the output when this is happening. All you need now is to add a copy constructor to the CCandyBox class.

# TRY IT OUT The Copy Constructor in a Derived Class

You can add the following code for the copy constructor to the public section of the derived CCandyBox class in Ex9_04:

```
// Derived class copy constructor
CCandyBox(const CCandyBox& initCB)
{
    cout << endl << "CCandyBox copy constructor called";

    // Get new memory
    m_Contents = new char[ strlen(initCB.m_Contents) + 1 ];

    // Copy string
    strcpy_s(m_Contents, strlen(initCB.m_Contents) + 1, initCB.m_Contents);
}
```

You can now run this new version (Ex9_05) of the last example with the following function main() to see how the new copy constructor works:

```
int main()
{
    CCandyBox chocBox(2.0, 3.0, 4.0, "Chockies"); // Declare and initialize
    CCandyBox chocolateBox(chocBox); // Use copy constructor

    cout << endl
         << "Volume of chocBox is * " << chocBox.Volume()
         << endl
         << "Volume of chocolateBox is * " << chocolateBox.Volume()
         << endl;
}
```

![](bbox=[0.1, 0.78, 0.15, 0.83])