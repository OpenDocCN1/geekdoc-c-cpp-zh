Enter a number (0 to stop): 0
The following initial elements are the same in the vector and the list:
5 6
The vector is lexicographically first.

Additionally, the following comparison algorithms work on a single range: all_of(), any_of(), and none_of(). Here are some examples:

```
// all_of()
vector vec2 { 1, 1, 1, 1 };
if (all_of(cbegin(vec2), cend(vec2), [] (int i){ return i == 1; })) {
    println("All elements are == 1");
} else {
    println("Not all elements are == 1");
}
```

```
// any_of()
vector vec3 { 0, 0, 1, 0 };
if (any_of(cbegin(vec3), cend(vec3), [] (int i){ return i == 1; })) {
    println("At least one element == 1");
} else {
    println("No elements are == 1");
}
```

```
// none_of()
vector vec4 { 0, 0, 0, 0 };
if (none_of(cbegin(vec4), cend(vec4), [] (int i){ return i == 1; })) {
    println("All elements are == 1");
} else {
    println("Some elements are == 1");
}
```

The output is as follows:
All elements are == 1
At least one element == 1
All elements are == 1

# Counting Algorithms

The non-modifying counting algorithms are count() and count_if(). The following example uses the count_if() algorithm to count the number of elements in a vector that satisfy a certain condition. The condition is given in the form of a lambda expression, which captures the value variable from its enclosing scope by value:

```
vector values { 1, 2, 3, 4, 5, 6, 7, 8, 9 };
int value { 3 };
auto tally { count_if(cbegin(values), cend(values),
                      [value] { return i > value; }) };
println("Found {} values > {}", tally, value);
```

The output is as follows:
Found 6 values > 3