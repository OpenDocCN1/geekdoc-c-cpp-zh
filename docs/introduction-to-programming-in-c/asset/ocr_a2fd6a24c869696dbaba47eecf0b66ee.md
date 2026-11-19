```
temp.x = x + z.x;
temp.y = y + z.y;
return temp; }
```

In the main function below, three OrderedPair objects are instantiated. Two are provided initial values using the overload constructor. The third is instantiated by the default constructor and will be assigned the result of executing the overloaded plus (+) operator.

```
int main ( ) {
    OrderedPair A (1, 3), B (2, 5);
    OrderedPair C;
    C = A + B;
    return EXIT_SUCCESS;
}
```

You will notice that this example contains no output to the user's terminal display. This is because there is no method defined in the class that will output the OrderedPair data for an object. In many environments, programmers will overload the << operator to display the data members of such an object. An overload of the << operator is a local solution to a very specific problem. Instead, we create a more general solution by creating a pair of class methods which retrieve the values of the x and y data members from an OrderedPair object. These methods can be used in many other contexts to retrieve the values of those data members. The two methods are defined in the class definition as follows:

```
double getX ( ) { return x; }
double getY ( ) { return y; }
```

Using these two methods, we can update the main function above to display the values of the data members of an object at the user's monitor.