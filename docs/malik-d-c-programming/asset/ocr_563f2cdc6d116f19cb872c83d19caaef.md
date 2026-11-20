```
complexType(double real = 0, double imag = 0);
//Constructor
//Initializes the complex number according to
//the parameters.
//Postcondition: realPart = real; imaginaryPart = imag;

complexType operator+
//Overload the operator +
(const complexType& otherComplex) const;

complexType operator*
//Overload the operator *
(const complexType& otherComplex) const;

bool operator== (const complexType& otherComplex) const;
//Overload the operator ==

private:
double realPart; //variable to store the real part
double imaginaryPart; //variable to store the
//imaginary part
};
#endif
```

Figure 13-2 shows a UML class diagram of the class complexType.

![](bbox=[0.22, 0.54, 0.87, 0.76])

FIGURE 13-2 UML class diagram of the class complexType

Next, we write the definitions of the functions to implement various operations of the class complexType.

The definitions of most of these functions are straightforward. We will discuss only the definitions of the functions to overload the stream insertion operator, <<, and the stream extraction operator, >>.