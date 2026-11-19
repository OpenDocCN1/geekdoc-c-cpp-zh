```
aPtr = temp;
}
return *this;
}
```

The operator= overload, like the default constructor, is considered to be such an important method that the compiler automatically defines an operator= overload for a class if the programmer has not already done so when programming of the class.
However, in the case of a class that manages null-terminated strings, that compiler-generated operator= overload will not do what the programmer would generally expect.
This is because the generated operator= overload will only copy the pointer value from one object of the class to the other, as is the case with the shallow copy constructor.

# 17.4.2 operator+= Overload

The purpose of an operator+= overload method with a class using a null-terminated string is related to that of its operator= overload method. It is to concatenate a string provided by a parameter object to the string currently retained by the this object, which is the target of the this reference. This operator overload accepts a parameter, which is a reference to an input object of a class like the string class, and returns a value, which is a reference to an output object of the same class. When the assignment is made, we understand that the receiving object already has a string assigned in Heap memory.
Sufficient new Heap memory for the concatenation of the two strings must be allocated, including one byte for the null-terminator of the new string. Then the initial string is copied to the new Heap memory, and the string from the parameter object is concatenated to that. Thereafter, the old Heap memory for the previous string of the this object must be