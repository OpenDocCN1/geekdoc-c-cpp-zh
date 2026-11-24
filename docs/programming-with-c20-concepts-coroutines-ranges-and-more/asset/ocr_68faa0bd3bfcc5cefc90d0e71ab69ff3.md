The types strong_ordering and weak_ordering have three different possible values, greater, equivalent, and less.

# 6.4.3 Another comparison strength: partial ordering

There is also a third category, partial_ordering. It has the same three values as weak_ordering: greater, equivalent and less. But it has an additional value, unordered. We should use this whenever we have a type that is not fully orderable. An example is a class with a float. For the values 0 and –0 of a float there is no ordering between them. Similarly, the value Not a Number (NaN) of a float is not comparable to anything. Choose partial_ordering when all six comparison operators are needed, but from some values none of a < b, a == b, and a > b needs to be true. That means that all the three checks can be false at the same time. Because of that, keep in mind that no STL algorithms will work with a type with a spaceship operator which returns std::partial_ordering. The same is true for std::set or std::map. It means that for these tasks, the return value is simply unordered.

We talk about equal, if we use equality comparison. When we use ordering comparison, this is equivalence.

These types can be compared to a numeric value. Table 6.1 on page 189 lists all the types and their corresponding values.

Instead of the numeric values, you can also use the comparison functions, as listed in Table 6.2 on page 189.

A real-world example of partial ordering is dressing. We have to put on underwear before we can put on pants. That part is orderable. It starts to get difficult when we talk about when to put on socks. We can put them on before or after putting on pants. And with which one do we start, left or right? Even if we establish a system like socks before pants, it doesn't help in which sock to put on first. But then, putting on shoes before socks isn't the right thing. In this example, we have parts in the clothing set which are unordered.

# 6.4.4 Named comparison functions

As we saw in the section before, the possible values of std::weak_ordering are less than (–1), equal (0), or greater (1). In the String class example in §6.3.1 on page 184, we did compare the result of Compare, which is of type std::weak_ordering to zero. Of course, this is the same for checking the result of the spaceship operator.