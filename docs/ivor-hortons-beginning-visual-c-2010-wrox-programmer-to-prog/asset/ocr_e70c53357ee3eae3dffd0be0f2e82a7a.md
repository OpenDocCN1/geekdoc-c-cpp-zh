```
cout << endl;
return 0;
}
```

# How It Works

You have a #include directive for the CandyBox.h header here, and because you know that that contains a #include directive for Box.h, you don't need to add a directive to include Box.h. You could put a #include directive for Box.h in this file, in which case, the #pragma once directive in Box.h would prevent its inclusion more than once. This is important because each class can only be defined once; two definitions for a class in the code would be an error.

After declaring a CBox object and two CCandyBox objects, you output the number of bytes that each object occupies. Let's look at the output:

```
myBox occupies 24 bytes
myCandyBox occupies 32 bytes
myHintBox occupies 32 bytes
myBox length is 6
```

The first line is what you would expect from the discussion in the previous chapter. A CBox object has three data members of type double, each of which is 8 bytes, making 24 bytes in all. Both the CCandyBox objects are the same size — 32 bytes. The length of the string doesn't affect the size of an object, as the memory to hold the string is allocated in the free store. The 32 bytes are made up of 24 bytes for the three double members inherited from the base class CBox, plus 4 bytes for the pointer member m_Contents, which makes 28 bytes. So, where did the other 4 bytes come from? This is due to the compiler aligning members at addresses that are multiples of 8 bytes. You should be able to demonstrate this by adding an extra member of type int, say, to the class CCandyBox. You will find that the size of a class object is still 32 bytes.

You also output the value of the m_Length member of the CBox object, myBox. Even though you have no difficulty accessing this member of the CBox object, if you uncomment the following statement in the function main(),

```
// myCandyBox.m_Length = 10.0; // uncomment this for an error
```

the program no longer compiles. The compiler generates the following message:

```
error C2247: 'CBox::m_Length' not accessible because 'CCandyBox' uses 'private' to inherit from 'CBox'
```

It says quite clearly that the m_Length member from the base class is not accessible because m_Length has become private in the derived class. This is because there is a default access specifier of private for a base class when you define a derived class — it's as if the first line of the derived class definition had been:

```
class CCandyBox: private CBox
```