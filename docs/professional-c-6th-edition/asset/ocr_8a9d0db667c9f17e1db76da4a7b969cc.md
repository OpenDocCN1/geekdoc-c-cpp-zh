# Converting a Range into a Container

Before C++23, it was not easy to convert a range into a container. C++23 introduces std::ranges::to() to make such conversions straightforward. This can also be used to convert the elements of a view into a container, as a view is a range. Even more, since a container is a range as well, you can use ranges::to() to convert one container into a different container, even with different element types.

The following code snippet demonstrates several uses of ranges::to(). The example also demonstrates special constructors for set and string, which accept the std::from_range tag as the first parameter and convert a given range into a set or string. All Standard Library containers now include such constructors.

```
// Convert a vector to a set with the same element type.
vector vec { 33, 11, 22 };
auto s1 { ranges::to_set(vec) };
print("{:n}", s1);
```

```
// Convert a vector of integers to a set of doubles, using the pipe operator.
auto s2 { vec | ranges::to<set<double>>() };
print("{:n}", s2);
```

```
// Convert a vector of integers to a set of doubles, using from_range constructor.
set<double> s3 { from_range, vec };
print("{:n}", s3);
```

```
// Lazily generate the integers from 10 to 14, divide these by 2,
// and store the result in a vector of doubles.
auto vec2 { views::iota(10, 15)
| views::transform([](const auto& v) { return v / 2.0; })
| ranges::to<vector<double>>() };
print("{:n}", vec2);
```

```
// Use views::split() and views::transform() to create a view
// containing individual words from a string, and then convert
// the resulting view to a vector of strings containing all the words.
string lorem { "Lorem ipsum dolor sit amet" };
auto words { lorem | views::split(' ')
| views::transform([](const auto& v) { return string { from_range, v }; })
| ranges::to<vector<string>>() };
print("{:n}", words);
```

The output is as follows:

```
11, 22, 33
11, 22, 33
11, 22, 33
5, 5.5, 6, 6.5, 7
"Lorem", "ipsum", "dolor", "sit", "amet"
```

C++23 also introduces a number of new member functions for Standard Library containers, providing for interoperability between containers and ranges. These member functions are of the form xyz_range(...), where xyz can be insert, append, prepend, assign, replace, push, push_front,