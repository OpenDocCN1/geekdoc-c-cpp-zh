```
class Fork : public Flatware {
private:
int numberTynes;
public:
Fork( ) { numberTynes = 4; } // typical number
void updateNumberTynes(int);
int retrieveNumberTynes( );
};
```

```
class Spoon : public Flatware {
private:
double capacity; // in multiples of teaspoons
public:
spoon( ) { capacity = 1; } // i.e. one teaspoon
void updateCapacity(double);
double retrieveCapacity( );
};
```

There are four other items of syntax that we need to pay attention to in these class definitions. The first is that the access mode to the data members in the Dependent classes is private. The keyword private assumes that the Dependent classes are at the top level of dependency, that their data members are not immediately available to any other program code, and that they must be accessed through methods of those classes.

The second item of syntax is the access qualifier public in each of the Dependent classes. The access qualifiers private or protected may also be supplied. However, in general, the keywords private or protected in this position require access to the data members of the Base class by using the public methods of the Base class. Accordingly, they are not commonly used because of this restriction of access, which requires that the methods of the Dependent class use methods of the Base class to access the data members of the Base class. Ordinarily, methods of Dependent classes are written to access data members of their Base class directly.