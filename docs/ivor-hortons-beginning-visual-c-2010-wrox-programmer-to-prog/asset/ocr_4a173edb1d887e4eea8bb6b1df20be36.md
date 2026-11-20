Classes that define function objects typically do not need data members and do not have a constructor defined, so there is minimal overhead in creating and using function objects. Function object classes are also usually defined as templates because this makes them very flexible, as you’ll see later in this chapter.

# THE OBJECT COPYING PROBLEM

Copying is implicit in passing arguments by value to a function. This is not a problem when the argument is of a fundamental type, but for arguments that are objects of a class type, it can be. The overhead arising from the copy operation for an object can be considerable, especially when the object owns memory that was allocated dynamically. Copying an object is achieved by calling the class copy constructor, so the efficiency of this class function is critical to execution performance. As you have seen with the CMessage class, the assignment operator also involves copying an object. However, there can be circumstances where such copy operators are not really necessary, and if you can find a way to avoid them in such situations, execution time may be substantially reduced. Rvalue reference parameters are the key to making this possible.

# Avoiding Unnecessary Copy Operations

A modified version of the CMessage class from Ex8_05.cpp will provide a basis for seeing how this works. Here’s a version of the class that implements the addition operator:

![](bbox=[0.05, 0.51, 0.1, 0.56])

```
```cpp
class CMessage
{
private:
   char* pmessage;        // Pointer to object text string
public:
   // Function to display a message
   void ShowIt() const
   {
      cout << endl << pmessage;
   }

// Overloaded addition operator
CMessage operator+(const CMessage& aMess) const
{
   cout << "Add operator function called." << endl;
   size_t len = strlen(pmessage) + strlen(aMess.pmessage) + 1;
   message = new char[len];
   strcpy_s(message, len, pmessage);
   strcat_s(message, len, aMess.pmessage);
   return message;
}

// Overloaded assignment operator for CMessage objects
CMessage& operator=(const CMessage& aMess)
```
```