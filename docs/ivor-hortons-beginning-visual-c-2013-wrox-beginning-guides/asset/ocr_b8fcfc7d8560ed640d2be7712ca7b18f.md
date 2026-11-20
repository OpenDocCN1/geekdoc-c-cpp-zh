```
m_Text.showIt();
}
```

```
// Overloaded addition operator
CMessage operator+(const CMessage& aMess) const
{
    cout << "CMessage add operator function called." << endl;
    CMessage message;
    message.m_Text = m_Text + aMess.m_Text;
    return message;
}
```

```
// Copy assignment operator for CMessage objects
CMessage& operator=(const CMessage& aMess)
{
    cout << "CMessage copy assignment operator function called." << endl;
    if(this != &aMess)        // Check addresses not equal
        m_Text = aMess.m_Text;
    }
    return *this;             // Return a reference to 1st operand
}
```

```
// Move assignment operator for CMessage objects
CMessage& operator=(CMessage&& aMess)
{
    cout << "CMessage move assignment operator function called." << endl;
    m_Text = aMess.m_Text;
    return *this;             // Return a reference to 1st operand
}
```

```
// Constructor definition
CMessage(const char* str = "Default message")
{
    cout << "CMessage constructor called." << endl;
    m_Text = CText(str);
}
```

```
// Copy constructor definition
CMessage(const CMessage& aMess)
{
    cout << "CMessage copy constructor called." << endl;
    m_Text = aMess.m_Text;
}
```

```
// Move constructor definition
CMessage(CMessage&& aMess)
{
    cout << "CMessage move constructor called." << endl;
    m_Text = aMess.m_Text;
}
```