# How It Works

The code in main() is more or less the same as in the previous example. Only the container definition is significantly different:

```
stack<Person, list<Person> > people;
```

The stack container stores Person objects and is based on a list<T> container in this instance. You could also use a vector<T> container, and if you omit the second type parameter, the stack will use a deque<T> container as a base.

The output demonstrates that a stack is indeed a last-in first-out container, as the order of names in the output is the reverse of the input.

# The array Container

The array<T, N> container that is defined in the array header stores an array of N elements of type T. The array<> container is very easy to use, and you can initialize it in the same way as an ordinary C++ array. For example:

```
std::array<int, 10> samples = { 1, 2, 3, 4, 5 };
```

The samples container stores 10 elements of type int. The first five are initialized by the values in the initializer list; the elements without initial values will be zero. If the elements were of a class type, any elements that were not already initialized would be initialized using the no-arg constructor for the element type.

Like the vector<> and list<> containers, you can work through all the elements in an array<> using an iterator.

```
for(auto iter = samples.begin(); iter != samples.end(); ++iter)
    cout << *iter << ' ';
```

Because it also behaves like an ordinary array, you can also use an index value to access the elements in an array<> container:

```
for(size_t i = 0 ; i < samples.size() ; ++i)
    cout << samples[i] << ' ';
```

Elements are indexed from zero, just like an ordinary array. The size() member returns the number of elements in the container, and you just use this in the for loop to control indexing over all the elements.

A further possibility for accessing elements in an array is to use the at() function. The argument is the index position of the element you want to access, and the operation will throw an exception of type out_of_range if the argument is not a valid index. You could therefore write the previous loop as:

```
for(size_t i = 0 ; i < samples.size() ; ++i)
    cout << samples.at(i) << ' ';
```