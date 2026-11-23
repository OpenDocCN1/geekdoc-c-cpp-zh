
## DISPLAY 11.13 A Call-by-Value Pointer Parameter (part 2 of 2)

### Sample Dialogue

```
Before call to function *p == 77
Inside function call *temp == 99
After call to function *p == 99
```

The situation is diagrammed in Display 11.14. Although the sample dialogue may make it look as if p were changed, the value of p was not changed by the function call to sneaky. Pointer p has two things associated with it: p's pointer value and the value stored where p points. Now, the value of p is a pointer (that is, a memory address). In the call to sneaky, the variable p contains the same pointer value (that is, the same memory address). The call to sneaky has changed the value of the variable pointed to by p, but it has not changed the value of p itself.

If the parameter type is a class or structure type that has member variables of a pointer type, the same kind of surprising changes can occur with call-by-value arguments of the class type. However, for class types, you can avoid (and control) these surprise changes by defining a copy constructor, as described in the next subsection.

## Copy Constructors

A copy constructor is a constructor that has one parameter that is of the same type as the class. The one parameter must be a call-by-reference parameter, and normally the parameter is preceded by the const parameter modifier, so it is a constant parameter. In all other respects, a copy constructor is defined in the same way as any other constructor and can be used just like other constructors.

## DISPLAY 11.14 The Function Call sneaky(p):

- 1. Before call to sneaky:
  - p [box] --> 77 [box]

- 2. Value of p is plugged in for temp:
  - p [box] --> 77 [box]
  - temp [box] --> 77 [box]

- 3. Change made to *temp:
  - p [box] --> 99 [box]
  - temp [box] --> 99 [box]

- 4. After call to sneaky:
  - p [box] --> 99 [box]

Called when an object is declared

For example, a program that uses the class StringVar defined in Display 11.11 might contain the following:

```cpp
StringVar Line(20), motto("Constructors can help.");
cout << "Enter a string of length 20 or less:\n";
Line.input_line(cin);
StringVar temp(Line); //Initialized by the copy constructor.
```

The constructor used to initialize each of the three objects of type StringVar is determined by the type of the argument given in parentheses after the object's name. The object Line is initialized with the constructor that has a parameter of type int; the object motto is initialized by the constructor that has a parameter of type const char []. Similarly, the object temp is initialized by the constructor that has one argument of type const StringVar&. When used in this way, a copy constructor is being used just like any other constructor.

A copy constructor should be defined so that the object being initialized becomes a complete, independent copy of its argument. So, in the declaration

```cpp
StringVar temp(Line);
```

The member variable temp.value is not simply set to the same value as line.value; that would produce two pointers pointing to the same dynamic array. The definition of the copy constructor is shown in Display 11.12. Note that in the definition of the copy constructor, a new dynamic array is created and the contents of one dynamic array are copied to the other dynamic array. Thus, in the previous declaration, temp is initialized so that its string value is equal to the string value of line, but temp has a separate dynamic array. Thus, any change that is made to temp has no effect on line.

As you have seen, a copy constructor can be used just like any other constructor. A copy constructor is also called automatically in certain other situations. Roughly speaking, whenever C++ needs to make a copy of an object, it automatically calls the copy constructor. In particular, the copy constructor is called automatically in three circumstances: (1) when a class object is declared and is initialized by another object of the same type, (2) when a function returns a value of the class type, and (3) whenever an argument of the class type is "plugged in" for a call-by-value parameter. In this case, the copy constructor defines what is meant by "plugging in."

### Call-by-value parameters

### Why a copy constructor is needed

To see why you need a copy constructor, let's see what would happen if we did not define a copy constructor for the class StringVar. Suppose we did not include the copy constructor in the definition of the class StringVar and suppose we used a call-by-value parameter in a function definition, for example:

```cpp
void show_string(StringVar the_string)
{
    cout << "The string is: "
         << the_string << endl;
}
```

Consider the following code, which includes a function call:

```
StringVar greeting("Hello");
showString(greeting);
cout << "After call: " << greeting << endl;
```

Assuming there is no copy constructor, things proceed as follows. When the function call is executed, the value of greeting is copied to the local variable the_string, so the_string.value is set equal to greeting.value. But these are pointer variables, so during the function call, the_string.value and greeting.value point to the same dynamic array, as follows:

![](img/c90b04008604404dac5baf37159858ca_708_0.png)

When the function call ends, the destructor for StringVar is called to return the memory used by the_string to the freestore. The definition of the destructor contains the following statement:

```
delete [] value;
```

Since the destructor is called with the object the_string, this statement is equivalent to:

```
delete [] the_string.value;
```

which changes the picture to the following:

![](img/c90b04008604404dac5baf37159858ca_708_1.png)

Since greeting.value and the_string.value point to the same dynamic array, deleting the_string.value is the same as deleting greeting.value. Thus, greeting.value is undefined when the program reaches the statement

```
cout << "After call: " << greeting << endl;
```

This cout statement is therefore undefined. The cout statement may by chance give you the output you want, but sooner or later the fact that greeting.value is undefined will produce problems. One major problem occurs when the object greeting is a local variable in some function. In this case the destructor will be called with greeting.value when the function call ends. That destructor call will be equivalent to

```
delete [] greeting.value;
```

But, as we just saw, the dynamic array pointed to by greeting.value has already been deleted once, and now the system is trying to delete it a second time. Calling delete twice to delete the same dynamic array (or other variable created with new) can produce a serious system error that can cause your program to crash.

That was what would happen if there were no copy constructor. Fortunately, we included a copy constructor in our definition of the class StringVar, so the copy constructor is called automatically when the following function call is executed:

```
StringVar greeting("Hello");
show_string(greeting);
```

The copy constructor defines what it means to “plug in” the argument greeting for the call-by-value parameter the_string, so that now the picture is as follows:

![](img/c90b04008604404dac5baf37159858ca_709_0.png)

Thus, any change that is made to the_string.value has no effect on the argument greeting, and there are no problems with the destructor. If the destructor is called for the_string and then called for greeting, each call to the destructor deletes a different dynamic array.

### Returned value

When a function returns a value of a class type, the copy constructor is called automatically to return the value specified by the return statement. If there is no copy constructor, then problems similar to what we described for value parameters will occur.

### When you need a copy constructor

If a class definition involves pointers and dynamically allocated memory using the new operator, then you need to include a copy constructor. Classes that do not involve pointers or dynamically allocated memory do not need a copy constructor.

### Assignment statements

Contrary to what you might expect, the copy constructor is not called when you set one object equal to another using the assignment operator.2 However, if you do not like what the default assignment operator does, you can redefine the assignment operator in the way described in the subsection entitled “Overloading the Assignment Operator.”
