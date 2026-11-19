# 19.9.2 The Subscript operator[]

Many lists and array-like classes offer an interface consistent with arrays but with additional functionality. The **subscript operator** `operator[]` is limited to a single parameter. It is usually used to provide index access to the elements of a container as you saw it in Example 5.16. Example 19.14 defines a container class that has built-in protection against out-of-range array indices and that uses the subscript operator `operator[]` ().

```
EXAMPLE 19.14 src/operators/vect1/vect1.h
[ . . . ]
class Vec {
public:
  explicit Vec(int n = 10);
  ~Vec() {
    delete []m_P;
  }
  int& operator[](int i) {
    assert (i >= 0 && i < m_Size);
    return m_P[i];
  }
  int ub() const {
    return (m_Size - 1);
  }
private:
  int* m_P;
  int m_Size;
};

Vec::Vec(int n) : m_Size(n) {
  assert(n > 0);
  m_P = new int[m_Size];
}

[ . . . ]
```

+   1. Access m_P[i].
+   2. Upper bound.

The client code in Example 19.15 defines an array of `Vec` objects. This provides something similar to a matrix-like structure, where there is one fixed dimension and