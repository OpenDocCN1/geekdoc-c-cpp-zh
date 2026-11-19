The following code

```
```cpp
Rational r1(4, 2);
Rational r2(2, 3);
cout << "r1 + r2 is " << (r1 + r2).toString() << endl;
```
```

displays

![](bbox=[0.253, 0.2, 0.896, 0.226])

+   14.1 How do you define an operator function for overloading an operator?
+   14.2 List the operators that cannot be overloaded.
+   14.3 Can you change the operator precedence or associativity by overloading?

# # 14.4 Overloading the Subscript Operator []

The subscript operator [] is commonly defined to access and modify a data field or an element in an object.

In C++, the pair of square brackets [] is called the _subscript operator_. You have used this operator to access array elements and the elements in a `string` object and a `vector` object. You can overload this operator to access the contents of the object if desirable. For example, you may wish to access the numerator and denominator of a `Rational` object `r` using `r[0]` and `r[1]`.

We first give an incorrect solution to overload the [] operator. We will then identify the problem and give a correct solution. To enable a `Rational` object to access its numerator and denominator using the [] operator, define the following function header in the `Rational.h` header file:

```
```cpp
int operator[](int index);
```
```

Implement the function in `Rational.cpp` as follows:

```
```cpp
1 int Rational::operator[](int index) <-- Partially correct
2 {
3 if (index == 0)
4 return numerator;
5 else
6 return denominator;
7 }
```
```

The following code

```
```cpp
Rational r(2, 3);
cout << "r[0] is " << r[0] << endl;
cout << "r[1] is " << r[1] << endl;
```
```

displays

![](bbox=[0.253, 0.835, 0.896, 0.88])

Can you set a new numerator or denominator like an array assignment such as the following?

```
```cpp
r[0] = 5;
r[1] = 6;
```
```