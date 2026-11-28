In addition, you can't pass an initializer list where a tuple is expected:

```
std::vector<std::tuple<int,float>> v { {1,1.0}, {2,2.0} }; // ERROR
std::tuple<int,int,int> foo() {
    return { 1, 2, 3 }; // ERROR
}
```

Note that it works for pair<>s and containers (except array<>s):

```
std::vector<std::pair<int,float>> v1 { {1,1.0}, {2,2.0} }; // OK
std::vector<std::vector<float>> v2 { {1,1.0}, {2,2.0} }; // OK
std::vector<int> foo2() {
    return { 1, 2, 3 }; // OK
}
```

But for tuples, you have to explicitly convert the initial values into a tuple (for example, by using make_tuple()):

```
std::vector<std::tuple<int,float>> v { std::make_tuple(1,1.0),
                                       std::make_tuple(2,2.0) }; // OK
std::tuple<int,int,int> foo() {
    return std::make_tuple(1,2,3); // OK
}
```

# Additional Tuple Features

For tuples, some additional helpers are declared, especially to support generic programming:

+   - tuple_size<tupletype>::value yields the number of elements.
+   - tuple_element<idx, tupletype>::type yields the type of the element with index idx (this is the type get() returns).
+   - tuple_cat() concatenates multiple tuples into one tuple.

The use of tuple_size<> and tuple_element<> shows the following example:

```
typename std::tuple<int,float,std::string>::type TupleType;
std::tuple_size<TupleType>::value // yields 3
std::tuple_element<1,TupleType>::type // yields float
```

You can use tuple_cat() to concatenate all forms of tuples, including pair<>s:

```
int n;
auto tt = std::tuple_cat (std::make_tuple(42,7.7,"hello"),
                          std::tie(n));
```

Here, tt becomes a tuple with all elements of the passed tuples, including the fact that the last element is a reference to n.