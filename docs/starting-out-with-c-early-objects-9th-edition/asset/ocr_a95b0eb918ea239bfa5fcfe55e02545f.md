Some operators, such as the stream input and output operators >> and <<, must be overloaded as stand-alone functions. Other operators may be overloaded either as member functions or stand-alone functions. Consider a class

```
class Length
{
private:
    int len_inches;
public:
    Length(int feet, int inches)
    {
        setLength(feet, inches);
    }
    Length(int inches) { len_inches = inches; }
    int getFeet() const { return len_inches / 12; }
    int getInches() const { return len_inches % 12; }
    void setLength(int feet, int inches)
    {
        len_inches = 12 * feet + inches;
    }
};
```

designed to represent length measurements. The class internally represents the length of an item in inches but allows its clients to specify measurements in feet and inches via a setLength() function. The class also provides member functions getFeet() and getInches() to allow the feet and inch components of a measurement to be separately retrieved.

# Overloading the Arithmetic and Relational Operators

Clients of the class must be able to add and subtract measurements. In addition, they should be able to compare two measurements to see if they are equal or if one of them is less or greater than the other. We will provide all these capabilities by overloading the operators +, -, <, and == as stand-alone functions. We start by adding the following declarations to the Length class:

```
friend Length operator+(Length a, Length b);
friend Length operator-(Length a, Length b);
friend bool operator<(Length a, Length b);
friend bool operator==(Length a, Length b);
```

To see how we arrive at these declarations, consider the addition and less-than operators. Addition needs to take two Length objects a and b as parameters and produce a third Length object that is the sum of a and b. Similarly, the less-than operator needs to take two Length objects as parameters and return a Boolean value.

To see how to write the code that implements these functions, consider again the addition operator. Given two input parameters a and b, it needs to return a Length object whose len_inches member is the sum of the len_inches members of a and b. This can be done by writing

```
Length operator+(Length a, Length b)
{
    Length result(a.len_inches + b.len_inches);
    return result;
}
```