# Adding operators to the Direction type

Although operator overloading is most commonly associated with classes, C++ also allows you to extend the definition of operators so that they work with enumerated types. This feature makes it possible to add two operators to the direction.h interface from Chapter 2 that make the enumerated Direction type considerably easier to use.

For exactly the same reasons that made it useful to overload the << operator for the Point class, it makes sense to define that operator for the Direction type as well. Given that the direction.h interface exports the directionToString function, the extended implementation of operator<< is straightforward:

```
```cpp
ostream & operator<<(ostream & os, Direction dir) {
    return os << directionToString(dir);
}
```
```

As with any function in a library interface, the body of this function belongs in direction.cpp, and its prototype must appear in direction.h.

Before introducing the second operator, which is both more important and more subtle, it is useful to take note of an unfortunate limitation in the capabilities provided by the Direction type. As you will discover in Chapter 9, it is often useful to iterate through the elements of the Direction type, cycling through the values NORTH, EAST, SOUTH, and WEST in order. To accomplish that goal, what you would like to do is use what seems to be the obvious for loop idiom, as follows:

```
```cpp
for (Direction dir = NORTH; dir <= WEST; dir++) . . .
```
```

Unfortunately, that statement doesn't quite work for the Direction type as it is currently defined. The problem is that the ++ operator doesn't work for enumerated types. To achieve the effect of dir++, you have to write the much less elegant expression

```
```cpp
dir = Direction(dir + 1)
```
```

Once again, operator overloading comes to the rescue. To make the standard for loop idiom work exactly as it should, all you have to do is overload the ++ operator for the Direction type. Doing so, however, is not quite as simple as it sounds. The ++ and -- operators are special in C++ because they occur in two forms. When they are written in the prefix position, as in the expression ++x, the operator is applied first and the value of the expression is the value at the end of the operation. When they are written in the suffix position, as in the expression x++, the value of the variable changes in exactly the same way, but the value of the expression is the value of the variable before the operation takes place.