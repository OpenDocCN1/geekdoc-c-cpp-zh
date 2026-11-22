```
{
    return Element<curveOrder>(lhs.
    value+i);
}
```

```
//"-" operator overload
friend Element<curveOrder> operator-(const
Element<curveOrder>& lhs, const
Element<curveOrder>& rhs)
{
    return Element<curveOrder>(lhs.
    value - rhs.value);
}
```

```
//"+" (binary) operator overload
friend Element<curveOrder> operator*(int
n, const Element<curveOrder>& rhs)
{
    return Element<curveOrder>(n*rhs.
    value);
}
```

```
//"*" (binary) operator overload
friend Element<curveOrder> operator*(const
Element<curveOrder>& lhs, const
Element<curveOrder>& rhs)
{
    return Element<curveOrder>(lhs.
    value * rhs.value);
}
```

```
//output stream handler
template<int T>
friend ostream& operator<<(ostream& os,
const Element<T>& opt)
{
    return os << opt.value;
}
```

```
};

//Template parameter 'curveOrder' is the order of the
finite field over which this curve is defined
template<int T>
class Point
{
    //elliptic curve pointer in which this point
    will belong
    EllipticCurve<curveOrder> *ellipticCurve;
    /*
```