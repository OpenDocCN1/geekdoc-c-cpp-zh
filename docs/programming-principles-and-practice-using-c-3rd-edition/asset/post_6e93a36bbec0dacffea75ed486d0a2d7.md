
indicate that if we have an iterator to one element we can get an iterator to the next. What is an iterator? An iterator is a rather abstract notion. For example, if p and q are iterators to elements of the same sequence:

| p==q | true if and only if p and q point to the same element or both point to one beyond the last element |
| p!=q | !(p==q) |
| *p | refers to the element pointed to by p |
| *p = val | writes to the element pointed to by p |
| val=*p | reads from the element pointed to by p |
| ++p | makes p refer to the next element in the sequence |
| p++ | or to one beyond the last element |

Clearly, the idea of an iterator is related to the idea of a pointer (§15.4). In fact, a pointer to an element of an array is an iterator. However, many iterators are not just pointers; for example, we can define a range-checked iterator that throws an exception (§20.7.2) if you try to make it point outside its [begin:end) sequence or dereference end. It turns out that we give you enormous flexibility and generality from having iterator as an abstract notion rather than as a specific type. This chapter and the next will give several examples.

> TRY THIS
> Write a function void copy(int* f1, int* e1, int* f2) that copies the elements of an array of ints defined by [f1:e1) into another [f2:f2+(e1-f1)). Use only the iterator operations mentioned above (not subscripting).

Iterators are used to connect our code (algorithms) to our data. The writer of the code knows about the iterators (and not about the details of how the iterators actually get to the data), and the data provider supplies iterators rather than exposing details about how the data is stored to all users. The result is pleasingly simple and offers an important degree of independence between algorithms and containers. To quote Alex Stepanov: “The reason STL algorithms and containers work so well together is that they don’t know anything about each other.” Instead, both understand about sequences defined by pairs of iterators.

![](img/6af7720f6819df1efc73b9c641320024_565_0.png)

In other words, algorithms no longer have to know about the bewildering variety of ways of storing and accessing data; they just have to know about iterators. Conversely, data providers no longer have to write code to serve a bewildering variety of users; they just have to implement an iterator for their kind of data. At the most basic level, an iterator is defined by just the `->`, `++`, `==`, and `!=` operators. That makes them simple and fast. To further increase flexibility and their range of uses, all STL containers are parameterized with their element type (§18.1.1) and an allocator (§18.2.1).

The STL framework consists of about a dozen containers and about 125 algorithms connected by iterators (Chapter 21). That's about 1,500 combinations represented by about 150 pieces of code. In addition, many organizations and individuals provide containers and algorithms in the style of the STL. The STL is probably the best-known and most widely used example of generic programming (§18.1.2, §21.1.2). If you know the basic concepts and a few examples, you can use the rest.

## 19.2.1 Back to the Jack-and-Jill example

Let's see how we can express the “find the element with the largest value” problem using the STL notation of a sequence:

```cpp
template<forward_iterator Iter>
Iter high(Iter first, Iter last)
    // return an iterator to the element in [first:last) that has the highest value
{
    Iter high = first;
    for (Iter p = first; p!=last; ++p)
        if (*high<*p)
            high = p;
    return high;
}
```

Note that we eliminated the local variable h that we had used to hold the highest value seen so far. When we don't know the name of the actual type of the elements of the sequence, the initialization by –1 seems completely arbitrary and odd. That's because it is arbitrary and odd! It was also an error waiting to happen: in our example –1 worked only because we happened not to have any negative velocities. We knew that “magic constants” such as –1, are bad for code maintenance (§3.3.1, §6.6.1, §9.1, etc.). Here, we see that they can also limit the utility of a function and can be a sign of incomplete thought about the solution; that is, “magic constants” can be – and often are – a sign of sloppy thinking.

Note that this “generic” high() can be used for any element type that can be compared using <. For example, we could use high() to find the lexicographically last string in a vector<string> (see exercise 7).

The high() template function can be used for any sequence defined by a pair of iterators. For example, we can exactly replicate our example program:

```cpp
double* get_from_jack(int* count);    // Jack fills an array and puts the number of elements in 'count
vector<double> get_from_jill();       // Jill fills the vector
```

```cpp
void fct()
{
    int jack_count = 0;
    double* jack_data = get_from_jack(&jack_count);
    vector<double> jill_data = get_from_jill();

    double* jack_high = high(jack_data,jack_data+jack_count);
    double* jill_high = high(jill_data.begin(),jill_data.end());
    cout << "Jill's high: " << *jill_high << "; Jack's high " << *jack_high;
    delete[] jack_data;
}
```

For the two calls here, the iterator template argument type for high() is double*. Apart from (finally) getting the code for high() correct, there is apparently no difference from our previous solution. To be precise, there is no difference in the code that is executed, but there is a most important difference in the generality of our code. The templated version of high() can be used for every kind of sequence that can be described by a pair of iterators. Before looking at the detailed conventions of the STL and the useful standard algorithms that it provides to save us from writing common tricky code, let's try this a couple of more ways of storing collections of data elements.

> TRY THIS
> We again left a serious error in that program. Find it, fix it, and suggest a general remedy for that kind of problem.

The process of analyzing pieces of code for similarities and generalizing them into a single piece of code is often called lifting. We can lift the Jack-and-Jill example further using ideas from the STL and the STL itself; see the exercises.

## 19.3 Linked lists

Consider again the graphical representation of the notion of a sequence:

![](img/6af7720f6819df1efc73b9c641320024_567_0.png)

Compare it to the way we visualize a vector in memory:

![](img/6af7720f6819df1efc73b9c641320024_567_1.png)

Basically, the subscript 0 identifies the same element as does the iterator v.begin(), and the subscript v.size() identifies the one-beyond-the-last element also identified by the iterator v.end().

The elements of the vector are consecutive in memory. That's not required by STL's notion of a sequence, and so it happens that there are many algorithms where we would like to insert an element in between two existing elements without moving those existing elements. The graphical representation of the abstract notion suggests the possibility of inserting elements (and of deleting elements) without moving other elements. The STL notion of iterators supports that.

The data structure most directly suggested by the STL sequence diagram is called a linked list. The arrows in the abstract model are usually implemented as pointers. An element of a linked list is part of a “link” consisting of the element and one or more pointers. A linked list where a link has just one pointer (to the next link) is called a singly-linked list and a list where a link has pointers to both the previous and the next link is called a doubly-linked list. We will sketch the implementation of a doubly-linked list, which is what the C++ standard library provides under the name of list. Graphically, it can be represented like this:

![](img/6af7720f6819df1efc73b9c641320024_568_0.png)

This can be represented in code as

```cpp
template<typename T>
struct Link {
    Link* prev; // previous link
    Link* succ; // successor (next) link
    T val; // the value
};
```

```cpp
template<typename T> struct List {
    Link<T>* first;
    Link<T>* last; // one beyond the last link
};
```

We can present the layout of a Link like this

![](img/6af7720f6819df1efc73b9c641320024_568_1.png)

There are many ways of implementing linked lists and presenting them to users. Here, we’ll just outline the key properties of a list (you can insert and delete elements without disturbing existing elements), show how we can iterate over a list, and give an example of list use.

When you try to think about lists, we strongly encourage you to draw little diagrams to visualize the operations you are considering. Linked-list manipulation really is a topic where a picture is worth 1K words. See also the list example in §15.7.
