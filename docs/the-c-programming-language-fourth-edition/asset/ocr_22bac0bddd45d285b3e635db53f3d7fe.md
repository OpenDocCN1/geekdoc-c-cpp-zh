```
// pointer to character
using PF = int(*)(double); // pointer to function taking a double and
returning an int Similar types can define the same name as a member alias:
template<class T>
class vector {
using value_type = T;
// every container has a value_type
// ...
};
```

168

# Types and Declarations

# Chapter 6

```
template<class T>
class list {
using value_type = T;
// every container has a value_type
// ...
};
```

For good and bad, type aliases are synonyms for other types rather than
distinct types. That is, an alias refers to the type for which it is an alias. For
example: