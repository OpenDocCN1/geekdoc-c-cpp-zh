```
void call_by_value(int x);
void call__by_const_reference(const int& x);
```

11. Given the following definitions:

```
const int x = 17;
class A
{
public:
    A();
    A(int x);
    int f() const;
    int g(const A& x);
private:
    int i;
};
```

Each of the three const keywords is a promise to the compiler that the compiler will enforce. What is the promise in each case?

# 11.2 OVERLOADING OPERATORS

> He's a smooth operator.

LINE FROM A SONG BY SADE (WRITTEN BY SADE ADU AND RAY ST. JOHN)

Earlier in this chapter, we showed you how to make the function add a friend
of the class Money and use it to add two objects of type Money (Display 11.3).
The function add is adequate for adding objects, but it would be nicer if you
could simply use the usual + operator to add values of type Money, as in the
last line of the following code:

```
Money total, cost, tax;
cout << "Enter cost and tax: ";
cost.input(cin);
tax.input(cin);
total = cost + tax;
```

instead of having to use the slightly more awkward

```
total = add(cost, tax);
```

Recall that an operator, such as +, is really just a function except that the
syntax for how it is used is slightly different from that of an ordinary function.
In an ordinary function call, the arguments are placed in parentheses after the
function name, as in the following:

```
add(cost, tax)
```

With a (binary) operator, the arguments are placed on either side of the
operator, as shown here:

```
cost + tax
```