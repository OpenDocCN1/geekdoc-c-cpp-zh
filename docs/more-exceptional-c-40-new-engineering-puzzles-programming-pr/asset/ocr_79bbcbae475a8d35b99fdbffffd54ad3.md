```
// ... more stuff ...
};
```

# 1. Use typename for Dependent Names

The problem with X is that instantiated_type is meant to refer to the typedef supposedly inherited from the base class X_base<B>. Unfortunately, at the time the compiler parses the inlined definition of X<A, B>::operator()(), dependent names (again, names that depend on the template parameters, such as the inherited X_base<instantiated_type> are not visible, and so the compiler will complain that it doesn't know what instantiated_type is supposed to mean. Dependent names become visible only later, at the point where the template is actually instantiated.

If you're wondering why the compiler couldn't just figure it out anyway, pretend that you're a compiler and ask yourself how you would figure out what instantiated_type means here. It's an illuminating exercise. Bottom line: You can't figure it out because you don't know what B is yet, and whether later on there might be a specialization for X_base<B> that makes X_base<B>::instantiated_type something unexpected—any type name, or even a member variable. In the unspecialized X_base template above, X_base<T>::instantiated_type will always be T, but there's nothing preventing someone from changing that when specializing. For example:

```
template<>
class X_base<int>
{
public:
    typedef Y instantiated_type;
};
```

Granted, the typedef's name would be a little misleading if they did that, but it's legal. Or even:

```
template<>
class X_base<double>
{
public:
    double instantiated_type;
};
```

Now the name is less misleading, but template X cannot work with X_base<double> as a base class, because instantiated_type is a member variable, not a type name.

In summary, the compiler won't know how to parse the definition of X<A, B>::operator()() unless we tell it what instantiated_type is—at minimum, whether it's a type or something else. Here we want it to be a type.