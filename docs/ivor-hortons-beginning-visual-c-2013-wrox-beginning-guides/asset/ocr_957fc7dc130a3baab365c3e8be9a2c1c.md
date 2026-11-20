```
CBox thatBox {4.0, 2.0, 10.0};
if(mediumBox < smallBox)
    cout << "mediumBox is smaller than smallBox" << endl;
if(mediumBox < bigBox)
    cout << "mediumBox is smaller than bigBox" << endl;
else
    cout << "mediumBox is not smaller than bigBox" << endl;
if(thatBox == mediumBox)
    cout << "thatBox is equal to mediumBox" << endl;
else
    cout << "thatBox is not equal to mediumBox" << endl;
return 0;
}
```

# How It Works

The prototype of the operator<() function is in the public section of the class. The only reason the definition is outside the class here is to demonstrate the possibility. You could just as well have put the definition inside the class, like the operator=() function. Then you wouldn't need to qualify the function name with CBox.

The main() function has two if statements using the < operator with CBox objects. These automatically call the overloaded operator function. If you want to confirm this, add an output statement to the operator function. There is also a statement using the == operator. The output from this example is:

```
Constructor called.
Constructor called.
Constructor called.
Constructor called.
mediumBox is smaller than bigBox
thatBox is equal to mediumBox
Destructor called.
Destructor called.
Destructor called.
Destructor called.
```

The output demonstrates that the if statements work fine with our operator functions, and the operator overload works with const and non-const objects. Being able to express the solution to CBox problems directly in terms of CBox objects beginning to be a realistic proposition.

# Implementing Full Support for Comparison Operators

With the current version of operator<(), there are a lot of things that you can't do. Specifying a problem solution in terms of CBox objects might well involve statements such as this:

```
if(aBox < 20.0)
// Do something...
```

Our class won't deal with that. If you use an expression comparing a CBox object with a numerical value, it won't compile. To support this capability, you would need to write another version of the operator<() function.