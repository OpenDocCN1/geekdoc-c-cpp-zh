```
24 // Return the radius of this circle
25 double Circle::getRadius() const
26 {
27     return radius;
28 }
29
30 // Set a new radius
31 void Circle::setRadius(double newRadius)
32 {
33     radius = (newRadius >= 0) ? newRadius : 0;
34 }
35
36 // Return the number of circle objects
37 int Circle::getNumberOfObjects()
38 {
39     return numberOfObjects;
40 }
```

Only instance member functions can be defined as constant functions. Like constant parameters, constant functions are for defensive programming. If your function mistakenly changes the value of data fields in a function, a compile error will be reported. Note that you can define only instance functions constant, not static functions. An instance get function should always be defined as a constant member function, because it does not change the contents of the object. If a function does not change the object being passed, you should define the parameter constant using the const keyword like this:

```
void printCircle(const Circle& c)
{
    cout << "The area of the circle of "
        << c.getRadius() << " is " << c.getArea() << endl;
}
```

Note that this code will not compile if the getRadius() or getArea() function is not defined const. If you use the Circle class defined in Listing 9.9, the preceding function will not compile, because the getRadius() and getArea() are not defined const. However, if you use the Circle class defined in Listing 10.9, the preceding function will compile, because the getRadius() and getArea() are defined const.

**Tip** You can use the const modifier to specify a constant reference parameter or a constant member function. You should use the const modifier consistently whenever appropriate.

**10.18** True or false? Only instance member functions can be defined as constant functions.

**10.19** What is wrong in the following class definition?

```
class Count
{
public:
    int count;
    Count(int c)
    {
        count = c;
    }
}
```