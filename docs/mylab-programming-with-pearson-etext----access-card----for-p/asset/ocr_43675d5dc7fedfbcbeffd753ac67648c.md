But, as we just saw, the dynamic array pointed to by greeting.value has already been deleted once and now the system is trying to delete it a second time. Calling delete twice to delete the same dynamic array (or other variable created with new) can produce a serious system error that can cause your program to crash.

That was what would happen if there were no copy constructor. Fortunately, we included a copy constructor in our definition of the class StringVar, so the copy constructor is called automatically when the following function call is executed:

```
StringVar greeting("Hello");
show_string(greeting);
```

The copy constructor defines what it means to “plug in” the argument greeting for the call-by-value parameter the_string, so that now the picture is as follows:

![](bbox=[0.35, 0.361, 0.75, 0.49])

Thus, any change that is made to the_string.value has no effect on the argument greeting, and there are no problems with the destructor. If the destructor is called for the_string and then called for greeting, each call to the destructor deletes a different dynamic array.

When a function returns a value of a class type, the copy constructor is called automatically to copy the value specified by the return statement. If there is no copy constructor, then problems similar to what we described for value parameters will occur.

If a class definition involves pointers and dynamically allocated memory using the new operator, then you need to include a copy constructor. Classes that do not involve pointers or dynamically allocated memory do not need a copy constructor.

Contrary to what you might expect, the copy constructor is not called when you set one object equal to another using the assignment operator. However, if you do not like what the default assignment operator does, you can redefine the assignment operator in the way described in the subsection entitled “Overloading the Assignment Operator.”