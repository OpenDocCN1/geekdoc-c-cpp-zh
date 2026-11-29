```
template<typename T>
ptg10564057
class Vector {
T v[4];
public:
friend Vector operator*<>(const Matrix<T>&, const Vector&);
// ...
};
```

```
template<typename T>
class Matrix {
Vector<T> v[4];
public:
friend Vector<T> operator*<>(const Matrix&, const Vector<T>&);
// ...
};
```

The <> after the name of the friend function is needed to make clear that the friend is a template function. Without the <> , a non-template function would be assumed. The multiplication operator can then be defined to access data from Vector and Matrix directly:

# Section 23.4.7

# Friends