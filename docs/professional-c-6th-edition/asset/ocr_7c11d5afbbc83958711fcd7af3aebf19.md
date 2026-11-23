```
return i; // Found it; return the index.
}
return {}; // Failed to find it; return empty optional.
}
```

This implementation uses the == operator to compare values. It's usually not advisable to compare floating-point types for equality using ==, but instead to use an epsilon test. The following overload of Find() for floating-point types uses an epsilon test implemented in an AreEqual() helper function instead of operator==:

```
template <std::floating_point T>
optional<size_t> Find(const T& value, const T* arr, size_t size)
{
    for (size_t i { 0 }; i < size; ++i) {
        if (AreEqual(arr[i], value)) {
            return i; // Found it; return the index.
        }
    }
    return {}; // Failed to find it; return empty optional.
}
```

AreEqual() is defined as follows, also using a type constraint. A detailed discussion of the mathematics behind the epsilon test logic is outside the scope of this book and not important for this discussion.

```
template <std::Floating_point T>
bool AreEqual(T x, T y, int precision = 2)
{
    // Scale the machine epsilon to the magnitude of the given values and
    // multiply by the required precision.
    return fabs(x - y) <= numeric_limits<T>::epsilon() * fabs(x + y) * precision
        || fabs(x - y) < numeric_limits<T>::min(); // The result is subnormal.
}
```

# Best Practices

As this section shows, concepts are a powerful mechanism to constrain types. They provide for a lot of flexibility. Always keep the following in mind:

+   - Prefer using predefined Standard Library concepts or combinations of them over writing your own, because writing your own complete and correct concepts is difficult and time-consuming.

+   - When you do write your own concepts, make sure they model semantic requirements, not just syntactic requirements. For example, if your code technically only requires operator== and <, don't write a concept that only requires the availability of those two operators because that would be a syntactical constraint. Instead, require the type to be orderable—that is a semantic constraint.

+   - By using proper semantic type requirements up front, you are less likely to have to add more requirements later. For example, if your class template is constrained with a concept that just requires operator== and <, then it could be that you might have to add a requirement in