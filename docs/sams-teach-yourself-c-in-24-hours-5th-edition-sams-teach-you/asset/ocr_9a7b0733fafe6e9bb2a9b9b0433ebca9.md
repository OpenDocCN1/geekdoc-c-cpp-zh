# The this Pointer

Every class member function has a hidden parameter: the this pointer. this points to the individual object. Therefore, in each call to GetAge() or SetAge(), the this pointer for the object is included as a hidden parameter.

The job of the this pointer is to point to the individual object whose function has been invoked. Usually, you don't need this; you just call functions and set member variables. Occasionally, however, you need to access the object itself (perhaps to return a pointer to the current object). It is at that point that the this pointer becomes so helpful.

Normally, you don't need to use the this pointer to access the member variables of an object from within functions of that object. You can, however, explicitly call the this pointer if you want to. The This program in Listing 11.4 illustrates how to make use of the this pointer.

# LISTING 11.4 The Full Text of This.cpp

```
1: #include <iostream>
2:
3: class Rectangle
4: {
5: public:
6:   Rectangle();
7:   ~Rectangle();
8:   void SetLength(int length) { this->itsLength = length; }
9:   int GetLength() const { return this->itsLength; }
10: void SetWidth(int width) { this->itsWidth = width; }
11: int GetWidth() const { return itsWidth; }
12:
13: private:
14:   int itsLength;
15:   int itsWidth;
16: };
17:
18: Rectangle::Rectangle()
19: {
20:   itsWidth = 5;
21:   itsLength = 10;
22: }
23:
24: Rectangle::~Rectangle()
25: {
26: }
27:
28: int main()
29: {
30:   Rectangle theRect;
31:   std::cout << "theRect is " << theRect.GetLength()
32:   << " feet long.\n";
33:   std::cout << "theRect is " << theRect.GetWidth()
33:<< " feet wide.\n";
```