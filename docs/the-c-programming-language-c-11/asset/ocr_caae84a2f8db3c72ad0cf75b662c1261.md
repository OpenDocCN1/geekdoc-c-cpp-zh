```
Vector::Vector(const Vector& a) // copy constructor
    :elem(new double[az]), // allocate space for elements
            sz(a.sz)
{
   for (int i=0; i!=sz; ++i) // copy elements
      elem[i]= a.elem[i];
}
```

The result of the **v2=v1** example can now be presented as:

![](bbox=[0.15, 0.29, 0.75, 0.4])

Of course, we need a copy assignment in addition to the copy constructor:

```
Vector& Vector::operator=(const Vector& a) // copy assignment
{
   double* p = new double[a.sz];
   for (int i=0; i!=a.sz; ++i)
      p[i]= a.elem[i];
   delete[] elem; // delete old elements
   elem = p;
   sz = a.sz;
   return *this;
}
```

The name **this** is predefined in a member function and points to the object for which the member function is called.

A copy constructor and a copy assignment for a class **X** are typically declared to take an argument of type **const X&**.

# 3.3.2 Moving Containers

We can control copying by defining a copy constructor and a copy assignment, but copying can be costly for large containers. Consider:

```
Vector operator+=(const Vector& a, const Vector& b)
{
   if (a.size()!=b.size())
      throw Vector_size_mismatch{};
   Vector res(a.size());
   for (int i=0; i!=a.size(); ++i)
      res[i]=a[i]+b[i];
   return res;
}
```