an equality comparison. This is independently true whether the dataset contains equivalent elements or not. The spaceship operator has a value for equality. For a particular dataset, this just may never be true.

From a strong_ordering, we can derive a weak_ordering, or even a partial_ordering. That's why these types are implicitly convertible to each other in this direction. The other way around does not work.

These implicit conversions happen automatically, for example, when we default operator<=> and let the compiler deduce the return type. Below is a more concrete example.

```
struct Weak {
    std::weak_ordering operator<=>(const Weak&) const = default;
};

struct Strong {
    std::strong_ordering
    operator<=>(const Strong&) const = default;
};

struct Combined {
    Weak w;
    Strong s;

    auto operator<=>(const Combined&) const = default;
};
```

We have the two types Weak and Strong. They both define a defaulted spaceship operator: Weak returns weak_ordering for the operator, while Strong returns strong_ordering. The third type Combined contains the former types as members. Combined declares a defaulted spaceship operator with return-type auto. The question is, what is the deduced type? The answer is that the compiler automatically determines the common comparison categories among all types. This type is then used as the deduced return type. A type-trait can also identify the common comparison category for you: std::common_comparison_category.

In case you would: for example, specify strong_ordering as the return type of the spaceship operator for Combined, the compiler would refuse to compile it.