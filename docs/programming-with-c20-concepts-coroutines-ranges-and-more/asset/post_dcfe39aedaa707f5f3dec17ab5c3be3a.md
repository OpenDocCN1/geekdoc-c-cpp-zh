
case for String that we saw earlier. A type without comparison operators is another option. Such types are unordered and not equality comparable.

After we figure out how the class should behave, we can decide which comparison operations a class needs. In general, every type should either overload

- **equality** only operator== and operator!=;
- **ordering** all comparison operators;
- **neither** none of the comparison operators.

With that, we have the comparison category and the required operators, whether they can be defaulted is a separate question.

### 6.4.2 The comparison strength: strong or weak

The next question is the category strength, whether it is strong or weak. This is only relevant if before we decided that the class provides ordering. Here the question for our type is, if we compare two objects, are they equal or equivalent? For example, String earlier is equal and so, the strength is strong. Should String compare the stored name only in a case-insensitive manner, the strength would be weak and the result of two strings being the same would not be equal but equivalent. Another class, for example, could access the stored name and perform a case-sensitive comparison, which would lead to another result.

For comparison-strength decision, you can use the following rule of thumb. Use strong if everything that is copied, in the copied constructor, is also part of the comparison. If only a subset of what is copied is compared, use weak. Subset also means that, if the comparison is done in a special way, as in case-insensitive comparison of a string. The strength then is also weak. The type strong_ordering corresponds to the term total ordering in mathematics.

As a real-world example for a strong_ordering consider the Russian Matrjoschka dolls. They are made of wood and usually colorfully painted. They come in an egg-like shape and are nestable. You either start or end up with a single piece that contains all the others. They nest into each other perfectly. There is only one order of sorting them by size. It cannot be changed without damaging the dolls, and there are never two of the same size in a set. This represents a strong ordering.

The types strong_ordering and weak_ordering have three different possible values, greater, equivalent, and less.

### 6.4.3 Another comparison strength: partial ordering

There is also a third category, partial_ordering. It has the same three values as weak_ordering: greater, equivalent and less. But it has an additional value, unordered. We should use this whenever we have a type that is not fully orderable. An example is a class with a float. For the values 0 and –0 of a float there is no ordering between them. Similarly, the value Not a Number (NaN) of a float is not comparable to anything. Choose partial_ordering when all six comparison operators are needed, but from some values none of a < b, a == b, and a > b needs to be true. That means that all the three checks can be false at the same time. Because of that, keep in mind that no STL algorithms will work with a type with a spaceship operator which returns std::partial_ordering. The same is true for std::set or std::map. It means that for these tasks, the return value is simply unordered.

We talk about equal, if we use equality comparison. When we use ordering comparison, this is equivalence.

These types can be compared to a numeric value. Table 6.1 on page 189 lists all the types and their corresponding values.

Instead of the numeric values, you can also use the comparison functions, as listed in Table 6.2 on page 189.

A real-world example of partial ordering is dressing. We have to put on underwear before we can put on pants. That part is orderable. It starts to get difficult when we talk about when to put on socks. We can put them on before or after putting on pants. And with which one do we start, left or right? Even if we establish a system like socks before pants, it doesn't help in which sock to put on first. But then, putting on shoes before socks isn't the right thing. In this example, we have parts in the clothing set which are unordered.

### 6.4.4 Named comparison functions

As we saw in the section before, the possible values of std::weak_ordering are less than (–1), equal (0), or greater (1). In the String class example in §6.3.1 on page 184, we did compare the result of Compare, which is of type std::weak_ordering to zero. Of course, this is the same for checking the result of the spaceship operator.

### Table 6.1: Comparison types and their values

| Category | -1 | 0 | +1 | Non-numeric values |
|---|---|---|---|---|
| strong_ordering | less | equal | greater | |
| weak_ordering | less | equivalent | greater | |
| partial_ordering | less | equivalent | greater | unordered |

This is one way to check the value of, in this case, std::weak_ordering. There is an alternative available, using one of the new named comparison functions in the namespace std, like is_eq. The named comparison functions are also available from the compare-header. Table 6.2 provides a complete list.

### Table 6.2: Named comparison functions

| Function | Operation |
|---|---|
| is_eq(partial_ordering cmp) | cmp == 0 |
| is_neq(partial_ordering cmp) | cmp != 0 |
| is_lt(partial_ordering cmp) | cmp < 0 |
| is_lteq(partial_ordering cmp) | cmp <= 0 |
| is_gt(partial_ordering cmp) | cmp > 0 |
| is_gteq(partial_ordering cmp) | cmp >= 0 |

Applied to the String example, the implementation of operator== uses is_eq instead of comparing to zero:

```
bool operator==(const String& other) const
{
    if(MLen != other.MLen) { return false; }

    // Using a named comparison function
    return std::is_eq(Compare(*this, other));
}
```

![](img/bbaff37bce544830ce49dff9e08d5e59_190_0.png)

Figure 6.1: The different comparison categories and how they relate to each other. Arrows show an is-a implicit conversion ability.

```
}
```

Using the named comparison functions makes the code speak a little more. Other than that, both ways are equivalent. You are free to choose the one that fits better in your code-base or coding style.

### 6.5 Converting between comparison categories

There are conversion rules between the different categories. A closer look at Table 6.2 on page 189 shows that all named comparison functions only expect partial_ordering. This is due to the ability of the different categories to be convertible into a less strict category. For example, strong_ordering can be converted into a weak_ordering. By that, we loosen some requirements. The other way around isn't possible, of course, as there is no way to add requirements to a type.

Figure 6.1 gives a graphic illustration of how the different categories convert to each other. They follow the natural order. Something that has strong_ordering can be converted to something weaker, in this case weak_ordering. Something that has an order has an equivalence check as well. Two objects which are equivalent can be translated to an equality comparison. This is independently true, whether the dataset contains equivalent elements or not. The spaceship operator has a value for equality. For a certain dataset, this just may never be true.

From a strong_ordering, we can derive a weak_ordering, or even a partial_ordering. That's why these types are implicitly convertible to each other in this direction. The other way around does not work.

These implicit conversions happen automatically, for example, when we default operator<=> and letting the compiler deduce the return-type. Below is a more concrete example.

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
}
```

We have the two types Weak and Strong. They both define a defaulted spaceship operator. Weak returns weak_ordering for the operator, while Strong returns strong_ordering. The third type Combined contains the former types as members. Combined declares a defaulted spaceship operator with return-type auto. The question is, what is the deduced type? The answer is that the compiler automatically determines the common comparison categories among all types. This type is then used as the deduced return-type. There is also a type-trait that can identify the common comparison category for you: std::common_comparison_category.

In case you would, for example, specify strong_ordering as return-type of the spaceship operator for Combined, the compiler would refuse to compile it.
