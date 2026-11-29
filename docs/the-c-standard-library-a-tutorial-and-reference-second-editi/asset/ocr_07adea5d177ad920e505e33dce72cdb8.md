```
class MyClass {
 ... 
 template <typename T>
 void f(T);
};
```

Here, `MyClass::f` declares a set of member functions for parameters of any type. You can pass any argument as long as its type provides all operations used by `f()`. This feature is often used to support automatic type conversions for members in class templates. For example, in the following definition, the argument `x` of `assign()` must have exactly the same type as the object it is called for:

```
template <typename T>
class MyClass {
 private:
 T value;
 public:
 void assign (const MyClass<T>& x) {  //x must have same type as *this
 value = x.value;
 }
 ... 
};
```

It would be an error to use different template types for the objects of the `assign()` operation even if an automatic type conversion from one type to the other is provided:

```
void f()
{

 MyClass<double> d;
 MyClass<int> i;

 d.assign(d);    // OK
 d.assign(i);    // ERROR: i is MyClass<int>
 // but MyClass<double> is required
}
```

By providing a different template type for the member function, you relax the rule of exact match. The member function template argument may have any template type, then, as long as the types are assignable:

```
template <typename T>
class MyClass {
 private:
 T value;
 public:
 template <typename X> // member template
 void assign (const MyClass<X>& x) {  // allows different template types
 value = x.getValue();
 }
}
```