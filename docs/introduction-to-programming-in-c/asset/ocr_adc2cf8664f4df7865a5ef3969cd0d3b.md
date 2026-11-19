Put_Nr and Get_Nr, where the various words or abbreviations are joined by underscore marks. This is not an important point, except that Hungarian notation stands out a little from its surrounding program text, and it can save us a few keystrokes.

# 12.2 Instantiating an Object of a class and Accessing It Using the Dot (.) Operator

The class name is used in the invoking program to declare (instantiate) any objects of the class as needed. Once the objects are declared, the methods of the class may be invoked on behalf of each of the declared objects. Each method may be invoked on behalf of one object at a time. This is done in C++ code by giving the name of the object, followed by a dot (.) followed by the name of the method, and then its actual parameter list. This technique is shown on behalf of the FirstClass object A in the small main function below.

In this main, a FirstClass object named A is declared. Then the putNr method is invoked to provide a value of 5 to the data member nr of the class, as shown by the hard-coded numeric literal. This is followed by the invocation of the getNr method to provide the value of that data member to a cout statement. Note that this main requires #include statements for the iostream and cstdlib system libraries.

```
int main() {
    FirstClass A;
    A.putNr(5);
    cout << "Value of nr data member in A object is "
         << A.getNr() << endl;
    return EXIT_SUCCESS;
}
```

The full program would appear as follows.