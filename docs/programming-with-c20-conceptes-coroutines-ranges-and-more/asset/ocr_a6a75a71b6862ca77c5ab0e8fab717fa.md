of boilerplate code and needed a deeper understanding of all these elements and their combination. With C++20, we can define a concept that has a requires-expression containing a simple requirement, with the name SupportsValidation and we are done.

```
template<typename T>
concept SupportsValidation = requires(T t)
{
    t.validate();
};
```

> **1.3 C++17: constexpr if**
> 
> This kind of if statement is evaluated at compile-time. Only one of the branches remains. The other is discarded at compile-time, depending on the condition. The condition needs to be a compile-time constant, for example, from a type-trait or a constexpr function.

Instead of applying the concept to a type as a requires-clause, or a trailing requires, or a type-constraint, we can use SupportsValidation inside the function template together with constexpr if and call validate on T only, if the method exists.

```
template<typename T>
void Send(const T& data)
{
    if constexpr(SupportsValidation<T>) { data.validate(); }
    // actual code sending the data
}

class ComplexType {
public:
    void validate() const;
};

class SimpleType {};
```