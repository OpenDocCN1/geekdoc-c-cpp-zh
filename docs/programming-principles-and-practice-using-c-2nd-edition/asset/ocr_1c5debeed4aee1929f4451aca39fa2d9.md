Well, data structures are the key to most significant applications. There are many thick and useful books about how to organize data, and much of that information could be described as answers to the question “How do I best store my data?” So, the answer is that we need many different kinds of containers, but it is too large a subject to adequately address here. However, we have already used vectors and strings (a string is a container of characters) extensively. In the next chapters, we will see lists, maps (a map is a tree of pairs of values), and matrices. Because we need many different containers, the language features and programming techniques needed to build and use containers are widely useful. In fact, the techniques we use to store and access data are among the most fundamental and most useful for all nontrivial forms of computing.

At the most basic memory level, all objects are of a fixed size and no types exist. What we do here is to introduce language facilities and programming techniques that allow us to provide containers of objects of various types for which we can vary the number of elements. This gives us a fundamentally useful degree of flexibility and convenience.

# 19.2 Changing size

What facilities for changing size does the standard library vector offer? It provides three simple operations. Given

```
vector<double> v(n); // vsize()==n
```

we can change its size in three ways:

```
v.resize(10); // v now has 10 elements
v.push_back(7); // add an element with the value 7 to the end of
// vsize() increases by: 1
v = v2; // assign another vector: v is now a
// vsize() now equals v2.size()
```

The standard library vector offers more operations that can change a vector's size, such as erase() and insert() (§B.4.7), but here we will just see how we can implement those three operations for our vector.

# 19.2.1 Representation

In §19.1, we showed the simplest strategy for changing size: just allocate space for the new number of elements and copy the old elements into the new space. However, if you resize often, that's inefficient. In practice, if we change the size once, we usually do so many times. In particular, we rarely see just one push_back().