```
```cpp
{
    cout << "CText copy constructor called." << endl;
    size_t len(strlen(txt.pText)+1);
    pText = new char[len];
    strcpy_s(pText, len, txt.pText);
}

// Move constructor definition
CText(CText&& txt)
{
    cout << "CText move constructor called." << endl;
    pText = txt.pText;
    txt.pText = nullptr;
}

// Destructor to free memory allocated by new
~CText()
{
    cout << "CText destructor called." << endl;   // Just to track what happens
    delete[] pText;                             // Free memory
}

// Assignment operator for CText objects
CText& operator=(const CText& txt)
{
    cout << "CText assignment operator function called." << endl;
    if(this == &txt)            // Check addresses, if equal
        return *this;           // return the 1st operand

    delete[] pText;             // Release memory for 1st operand
    size_t len(strlen(txt.pText)+1);
    pText = new char[len];

    // Copy 2nd operand string to 1st
    strcpy_s(pText, len, txt.pText);   // Return a reference to 1st operand
    return *this;
}

// Move assignment operator for CText objects
CText& operator=(CText&& txt)
{
    cout << "CText move assignment operator function called." << endl;
    delete[] pText;             // Release memory for 1st operand
    pText = txt.pText;
    txt.pText = nullptr;        // Return a reference to 1st operand
    return *this;
}

// Overloaded addition operator
CText operator+(const CText& txt) const
{
    cout << "CText add operator function called." << endl;
    size_t len(strlen(pText) + strlen(txt.pText) + 1);
    CText aText;
    aText.pText = new char[len];
    strcpy_s(atext.pText, len, pText);
```
```