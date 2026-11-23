# DISPLAY 11.6 Overloading a Unary Operator

```
```cpp
//Class for amounts of money in U.S. currency.
class Money
{
public:
    friend Money operator +(const Money& amount1, const Money& amount2);
    friend Money operator -(const Money& amount1, const Money& amount2);
    //Precondition: amount1 and amount2 have been given values.
    //Returns amount1 minus amount2.
    friend Money operator -(const Money& amount);
    //Precondition: amount has been given a value.
    //Returns the negative of the value of amount.
    friend bool operator ==(const Money& amount1, const Money& amount2);
    Money(long dollars, int cents);
    Money(long dollars);
    Money( );
    double get_value( ) const;
    void input(istream& ins);
    void output(ostream& outs) const;
private:
    long all_cents;
};
```
```

This is an improved version
of the class Money given
in Display 11.5.

We have omitted the include
directives and some of the
comments, but you should include
them in your programs.

<Any additional function declarations as well as the main part of the program go here.>

```
```cpp
Money operator -(const Money& amount1, const Money& amount2)
{
    Money temp;
    temp.all_cents = amount1.all_cents - amount2.all_cents;
    return temp;
}
```
```

```
```cpp
Money operator -(const Money& amount)
{
    Money temp;
    temp.all_cents = -amount.all_cents;
    return temp;
}
```
```

<The other function definitions are the same as in Display 11.5.>