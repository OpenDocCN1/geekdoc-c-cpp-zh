![](bbox=[0.22, 0.06, 0.94, 0.36])

# FIGURE 12.8 Encapsulation Draws Clear Boundaries Around Classes; Failing to Encapsulate Classes Can Lead to Chaos.

```
// Encapsulated interface --
// avoids errors due to misuse
private
int month;
int day;
int year;

public:
void setDate(
int newMonth, int newDay,
int newYear);
// Checks that the new date is
// valid; otherwise, leaves the
// value unchanged
```

```
// Unencapsulated interface --
// potential source of bugs
public:
int month;
int day;
int year;
```

The interface on the right allows client code to directly change the fields of a `Date` object. Thus, if the client code assigns values 14, 206, and 83629 to these fields, you end up with a nonsense date of the 206th day of the 14th month of the year 83629. The encapsulated implementation on the left makes these fields `private`. It then provides a `public` method that takes date values as arguments and checks that the date is valid before changing the fields within the object.

This example shows that there is no special C++ syntax for encapsulation. Rather, we achieve encapsulation by carefully designing the class interface to ensure that its objects have complete control over what information enters and leaves them.

Encapsulation greatly simplifies the work of a programming team, because each class can be developed by a different team member, without worrying about how other classes are being implemented. In a large project, encapsulation permits each programmer to work independently in a different area. As long as each class meets its design specification, then the separate classes can interact safely.

Design specification The written description of the behavior of a class with respect to its interface.