End of main
Deleting object number 2 for value C
Deleting object number 1 for value B
Deleting object number 0 for value A

# 12.8 Example of Programming for an OrderedPair class

In the two examples that follow in this section and the next, pay attention to the problem analyses for each. Good object-oriented problem analysis may take many forms.

However, its main purpose is to explicitly describe the needs for which a program will be written. For example, you will see that the calling program that demonstrates the OrderedPair class needs to declare a minimum of two objects in order to complete its work, while the calling program that uses the AddSum class requires the declaration of only one object.

The first example below uses a two-dimensional point, i.e., a point in a plane. Such a point requires only two coordinates expressed as an ordered pair of numbers to be fully identified. These are retained in the private data members x and y, which are defined as double-precision. Also, we see that there are ten methods specified for the OrderedPair class, which will access the data members of the objects of the class in various ways. These methods will be fully defined subsequent to the class definition itself.

```
class OrderedPair {
public:
    OrderedPair ();
    OrderedPair (double, double);
    OrderedPair (OrderedPair&);
    ~OrderedPair();
```