# LISTING 11.5 Continued

```
42: pConstPtr->SetWidth(10);
43:
44: std::cout << "pRect width: "
45: << pRect->GetWidth() << " feet\n";
46: std::cout << "pConstRect width: "
47: << pConstRect->GetWidth() << " feet\n";
48: std::cout << "pConstPtr width: "
49: << pConstPtr->GetWidth() << " feet\n";
50: return 0;
51: }
```

This program displays the following output:

pRect width: 5 feet
pConstRect width: 5 feet
pConstRect width: 5 feet
pRect width: 10 feet
pConstRect width: 5 feet
pConstPtr width: 10 feet

Lines 3–17 declare Rectangle. Line 12 declares the GetWidth() member function const. Line 29 declares a pointer to a Rectangle. Line 30 declares pConstRect, which is a pointer to a constant Rectangle. Line 31 declares pConstPtr, which is a constant pointer to Rectangle.

Lines 33–38 display the value of the widths.

In line 40, pRect is used to set the width of the rectangle to 10. In line 41, pConstRect would be used, but it was declared to point to a constant Rectangle. Therefore, it cannot legally call a non-const member function and is commented out. On line 31, pConstPtr is declared to be a constant pointer to a rectangle. In other words, the pointer is constant and cannot point to anything else, but the rectangle is not constant.

> **By the Way**
> 
> When you declare an object to be const, you are, in effect, declaring that the this pointer is a pointer to a const object. A const this pointer can be used only with const member functions.
> 
> Constant objects and constant pointers are discussed again in the next hour, when references to constant objects are discussed.

# Summary

Pointers can be created to point to simple data types like integers and to objects as well.

Objects can be created and deleted on the heap. If you have declared an object, you can declare a pointer to that class and instantiate the object on the heap.