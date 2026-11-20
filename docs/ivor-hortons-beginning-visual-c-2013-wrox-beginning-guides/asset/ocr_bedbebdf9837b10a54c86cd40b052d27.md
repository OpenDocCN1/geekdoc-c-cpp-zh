# THE OBJECT COPYING PROBLEM

Copying is implicit in passing arguments by value to a function. This is not a problem when the argument is of a fundamental type, but for arguments that are objects of a class type, it can be.
The overhead for copying an object can be considerable, especially when the object is large or owns memory that was allocated dynamically. The copy constructor copies an object so the efficiency of this function is critical to execution performance. As you saw with the CMessage class, the assignment operator also involves copying an object. However, there are circumstances where such copy operations are not really necessary, and if you can find a way to avoid them in such situations, execution time can be reduced. Rvalue reference parameters are the key to making this possible.

# Avoiding Unnecessary Copy Operations

A modified version of the CMessage class from Ex8_05.cpp will provide a basis for seeing how this works. Here's a version of the class that implements the addition operator:

```
class CMessage
{
private:
    char* m_pMessage;          // Pointer to object text string

public:
    // Function to display a message
    void showIt() const
    {
        cout << m_pMessage << endl;
    }

// Overloaded addition operator
CMessage operator+(const CMessage& aMess) const
{
    cout << "Add operator function called." << endl;
    size_t len (strlen(m_pMessage) + strlen(aMess.m_pMessage) + 1);
    CMessage message;
    message.m_pMessage = new char[len];
    strcpy_s(message.m_pMessage, len, m_pMessage);
    strcat_s(message.m_pMessage, len, aMess.m_pMessage);
    return message;
}

// Overloaded assignment operator for CMessage objects
CMessage& operator=(const CMessage& aMess)
{
    cout << "Assignment operator function called." << endl;
    if(this != &aMess)        // Check addresses are not equal
    {
        // Release memory for 1st operand
        delete[] m_pMessage;
        size_t length (strlen(aMess.m_pMessage) + 1);
        m_pMessage = new char[length];

    // Copy 2nd operand string to 1st
```