```
```cpp
Complex::Complex(double realPart) :
    m_R(realPart), m_I(0) {
}
```
```

```
```cpp
Complex::Complex() : m_R(0.0), m_I(0.0) {
}
```
```

```
```cpp
string Complex::toString() const {
    ostringstream strbuf;
    strbuf << '(' << m_R << ", " << m_I << ')';
    return strbuf.str();
}
```
```

```
```cpp
int main() {
    Complex C1;
    Complex C2(3.14);
    Complex C3(6.2, 10.23);
    cout << C1.toString() << '\t' << C2.toString()
         << C3.toString() << endl;
}
```
```

# 1 Member initialization list.

The default constructor for this class gives default initialization to the two data members of the object C1. That initialization is the same kind that would be given to a pair of variables of type double in the following code fragment:

```
```cpp
double x, y;
cout << x << '\t' << y << endl;
```
```

# QUESTION

![](bbox=[0.08, 0.76, 0.16, 0.82])

What would you expect to be the output of that code?