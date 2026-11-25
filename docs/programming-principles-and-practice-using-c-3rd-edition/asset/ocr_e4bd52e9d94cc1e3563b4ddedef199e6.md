indicate that if we have an iterator to one element we can get an iterator to the next. What is an iterator? An iterator is a rather abstract notion. For example, if p and q are iterators to elements of the same sequence:

| p==q | true if and only if p and q point to the same element or both point to one beyond the last element |
| p!=q | !(p==q) |
| *p | refers to the element pointed to by p |
| p->val | writes to the element pointed to by p |
| val=*p | reads from the element pointed to by p |
| ++p | makes p refer to the next element in the sequence |
| p++ | or to one beyond the last element |

Clearly, the idea of an iterator is related to the idea of a pointer (§15.4). In fact, a pointer to an element of an array is an iterator. However, many iterators are not just pointers; for example, we can define a range-checked iterator that throws an exception (§20.7.2) if you try to make it point outside its [begin:end) sequence or dereference end. It turns out that we give you enormous flexibility and generality from having iterator as an abstract notion rather than as a specific type. This chapter and the next will give several examples.

> TRY THIS
> Write a function void copy(int* f1, int* e1, int* f2) that copies the elements of an array of ints defined by [f1:e1) into another [f2:f2+(e1-f1)). Use only the iterator operations mentioned above (not subscripting).

Iterators are used to connect our code (algorithms) to our data. The writer of the code knows about the iterators (and not about the details of how the iterators actually get to the data), and the data provider supplies iterators rather than exposing details about how the data is stored to all users. The result is pleasingly simple and offers an important degree of independence between algorithms and containers. To quote Alex Stepanov: “The reason STL algorithms and containers work so well together is that they don’t know anything about each other.” Instead, both understand about sequences defined by pairs of iterators.

![](bbox=[0.32, 0.69, 0.72, 0.81])

In other words, algorithms no longer have to know about the bewildering variety of ways of storing and accessing data; they just have to know about iterators. Conversely, data providers no longer have to write code to serve a bewildering variety of users; they just have to implement an iterator