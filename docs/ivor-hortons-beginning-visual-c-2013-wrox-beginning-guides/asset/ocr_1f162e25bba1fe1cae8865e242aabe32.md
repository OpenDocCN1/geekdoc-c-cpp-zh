![](bbox=[0.146, 0.106, 0.646, 0.313])

# FIGURE 8-2

```
if (box1 < box2)
   cout << "box1 is less than box2" << endl;
```

The expression between the parentheses will call our operator function, so the statement is equivalent to:

```
if (box1.operator< (box2))
   cout << "box1 is less than box2" << endl;
```

The correspondence between the CBox objects in the expression and the operator function parameters is illustrated in Figure 8-2.

Let's look at how the code for the operator<() function works:

```
// Operator function for 'less than', which
// compares volumes of CBox objects.
bool CBox::operator<(const CBox& aBox) const
{
   return this->volume() < aBox.volume();
}
```

Using a reference parameter avoids copying of the argument when the function is called. Because the function does not alter the object for which it is called, you can declare the parameter as const. If you don't do this, you won't be able to use the operator with a const CBox object as the right operand. You also declare the function to be const because it doesn't modify the CBox object for which it is called.

The return expression uses the volume() member to calculate the volume of the object pointed to by this, and compares the result with the volume of aBox using the basic operator <.

Comparing CBox objects for equality is just as easy to implement:

```
bool CBox::operator==(const CBox& aBox) const
{
   return this->volume() == aBox.volume();
}
```

This implementation assumes two objects are equal if the volumes are the same. You might want to define equality differently though. A more stringent and perhaps more realistic implementation for equality might be that the objects had identical dimensions, but I'll leave that for you to explore.