```
{ return m_Length*m_Width*m_Height; }

// Constructor
Box() : m_Length(1.0), m_Width(1.0), m_Height(1.0)()

// Constructor
Box(double lv, double wv, double hv)
: m_Length(lv), m_Width(wv), m_Height(hv)()

public protected:
double m_Length;
double m_Width;
double m_Height;
};
```

```
// Stack.h for Ex9_16
public ref class Stack
{
private:
// Defines items to store in the stack
ref struct Item
{
Object^ Obj; // Handle for the object in this item
Item^ Next; // Handle for next item in the stack or nullptr

// Constructor
Item(Object^ Obj, Item^ next) : Obj(obj), Next(next)()
};

Item^ Top; // Handle for item that is at the top

public:
// Push an object onto the stack
void Push(Object^ obj)
{
Top = gcnew Item(obj, Top); // Create new item and make it the top
}

// Pop an object off the stack
Object^ Pop()
{
if(Top == nullptr) // If the stack is empty
return nullptr; // return nullptr

Object^ obj = Top->Obj; // Get box from item
Top = Top->Next; // Make next item the top
return obj;
}
};
```

The IContainer interface class, the Box class, and the Stack class are now in this library. The changes to the original definitions for these classes are shaded. Each class is now public, which makes them accessible from an external assembly. The fields in the Box class are public protected, which means that they are