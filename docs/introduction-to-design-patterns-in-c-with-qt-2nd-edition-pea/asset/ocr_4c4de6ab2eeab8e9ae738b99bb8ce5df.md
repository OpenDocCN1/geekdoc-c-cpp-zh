# 2.5.1 UML Relationships

UML is especially good at describing relationships between classes. Jumping ahead a bit to Example 2.22, we will describe an important relationship in UML. In that example we introduce a Point class to represent a geometric point on the screen, and a Square class to represent a geometric shape on the screen. Point has two int data members, and Square has two Point data members. The two Point data members, because they are class objects, are regarded as subobjects of Square. The Square object is regarded as the parent of its Point subobjects; when a Square object is destroyed, so are its subobjects. That makes the subobjects of the parent object, and the relationship is called composition. In Figure 2.2, the filled-in diamonds indicate that the instances of that class are composed (at least partially) of instance(s) of the class on the other end of the relationship connector.

![](bbox=[0.31, 0.4, 0.68, 0.6])

# FIGURE 2.2 Composition

# 2.6 Friends of a Class

Now that you know about accessibility rules, you need to know how to occasionally break them. The friend mechanism makes it possible for a class to allow nonmember functions to access its private data. The keyword friend is followed by a class or a function declaration. friend declarations are located inside a class definition. Here are some syntax examples.

```
class Timer {
friend class Clock;
friend void Time::toString();
friend ostream operator <<(ostream& os, const Timer& obj);
[...]
}
```