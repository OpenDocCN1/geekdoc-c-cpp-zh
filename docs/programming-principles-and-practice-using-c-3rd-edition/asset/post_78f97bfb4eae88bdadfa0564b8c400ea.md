
class Link;
class iterator;
class const_iterator; // like iterator, but not allowing writes to elements
// ...

iterator begin();
const_iterator begin() const;
iterator end();
const_iterator end() const;

size_type size();
// ...
};

## 19.4.1 Container traversal

Using size(), we can traverse one of our vectors from its first element to its last. For example:

```
void print1(const vector<double>& v)
{
    for (int i = 0; i<v.size(); ++i)
        cout << v[i] << '\n';
}
```

However, this doesn't work for lists because list does not provide subscripting. However, we can traverse a standard-library vector and list using iterators. For example:

```
void print2(const vector<double>& v, const list<double>& lst)
{
    for (vector<double>::iterator p = v.begin(); p!=v.end(); ++p)
        cout << *p << '\n';

    for (list<double>::iterator p = lst.begin(); p!=lst.end(); ++p)
        cout << *p << '\n';
}
```

This works for both the standard-library containers and for our Vector and List.

In generic code, type names can get unpleasantly long. We don't really like to type names like Vector<T>::iterator repeatedly and we know that the value returned by begin() is an iterator of the appropriate type. So we typically use auto to simplify such code:

```
void print2(const vector<double>& v, const list<double>& lst)
{
    for (auto p = v.begin(); p!=v.end(); ++p)
        cout << *p << '\n';

    for (auto p = lst.begin(); p!=lst.end(); ++p)
        cout << *p << '\n';
}
```

When we don’t need the position of an element, we can do better still. The range-for-loop is simply “syntactic sugar” for a loop over a sequence using iterators, so we get:

```
void print3(const vector<double>& v, const list<double>& lst)
{
    for (double x : v)
        cout << x << '\n';

    for (double x : lst)
        cout << x << '\n';
}
```

The techniques used for print2() and print3() can be used for all standard-library containers (§20.6).

## 19.4.2 insert() and erase()

The standard-library vector is our default choice for a container. It has most of the desired features, so we use alternatives only if we have to. Its main problem is its habit of moving elements when we do list operations (insert() and erase()) that can be costly when we deal with vectors with many elements or vectors of large elements. Don’t be too worried about that, though. We have been quite happy reading half a million floating-point values into a vector using push_back() – measurements confirmed that pre-allocation didn’t make a noticeable difference. Always measure before making significant changes in the interest of performance. Even for experts, guessing about performance is very hard.

Moving elements also implies a logical constraint: don’t hold iterators or pointers to elements of a vector when you do list operations (such as insert(), erase(), and push_back()): if an element moves, your iterator or pointer will point to the wrong element or to no element at all. This is the principal advantage of lists (and maps (§19.4.2)) over vectors. If you need a collection of large objects or objects that you want to point from many places in a program, consider using a list.

Let’s compare insert() and erase() for a vector and a list. First we take an example designed only to illustrate the key points:

```
vector<int>::iterator p = v.begin();    // take a vector
++p; ++p; ++p;                          // point to its 4th element
vector<int>::iterator q = p;
++q;                                    // point to its 5th element
```

![](img/6af7720f6819df1efc73b9c641320024_574_0.png)

```
p = v.insert(p,99); // p points to the inserted element
```

![](img/6af7720f6819df1efc73b9c641320024_575_0.png)

Note that q is now invalid. The elements may have been reallocated as the size of the vector grew. If v had spare capacity, so that it grew in place, q most likely points to the element with the value 3 rather than the element with the value 4, but don't try to take advantage of that.

```
p = v.erase(p); // p points to the element after the erased one
```

![](img/6af7720f6819df1efc73b9c641320024_575_1.png)

That is, an insert() followed by an erase() of the inserted element leaves us back where we started, but with q invalidated. However, in between, we moved all the elements after the insertion point, and maybe all elements were relocated as v grew.

```
list<int>::iterator p = lst.begin(); // take a list
++p; ++p; ++p; // point to its 4th element
list<int>::iterator q = p;
++q; // point to its 5th element
```

![](img/6af7720f6819df1efc73b9c641320024_575_2.png)

```
p = lst.insert(p,99); // p points to the inserted element
```

![](img/6af7720f6819df1efc73b9c641320024_575_3.png)

Note that q still points to the element with the value 4.

```
p = lst.erase(p); // p points to the element after the erased one
```

![](img/6af7720f6819df1efc73b9c641320024_576_0.png)

Again, we find ourselves back where we started. However, for list as opposed to for vector, we didn't move any elements and q was valid at all times.

## 19.4.3 Adapting our vector to the STL

After adding begin(), end(), and the type aliases in §19.4, our Vector now just lacks insert() and erase() to be as close an approximation of std::vector as we need it to be:

```
template<Element T, Allocator A = allocator<T>> class Vector { Vector_rep<A> r; public: // ... iterator insert(iterator p, const T& val); iterator erase(iterator p); };
```

We again used a pointer to the element type, T*, as the iterator type. That's the simplest possible solution. We left providing a range-checked iterator as an exercise (exercise 18).

Typically, people don't provide list operations, such as insert() and erase(), for data types that keep their elements in contiguous storage, such as vector. However, list operations, such as insert() and erase(), are immensely useful and surprisingly efficient for vectors with small elements or small numbers of elements. We have repeatedly seen the usefulness of push_back(), which is another operation traditionally associated with lists.

Basically, we implement Vector<T>::erase() by copying all elements after the element we erase (remove, delete). Using the definition of Vector from §18.1.1 with the additions from §18.4.4 and §19.4, we get

```
template<Element T, Allocator A> Vector<T,A>::iterator erase(iterator p) { if (p==end()) return p; move(p+1,r.sz,p); // move each element one position to the left destroy_at(r.elem[--r.sz-1]); // destroy surplus last element --r.sz; return p; }
```

We use standard-library functions move() and destroy_at to avoid messier lower-level facilities.

It is easier to understand such code if you look at a graphical representation:

![](img/6af7720f6819df1efc73b9c641320024_577_0.png)

The code for erase() is quite simple, but it may be a good idea to try out a couple of examples by drawing them on paper. Is the empty Vector correctly handled? Why do we need the p!=end() test? What if we erased the last element of a Vector? Would this code have been easier to read if we had used the subscript notation?

Implementing Vector<T,A>::insert() is a bit more complicated:

```
template<Element T, Allocator A>
Vector<T,A>::iterator Vector<T,A>::insert(iterator p, const T& val)
{
    int index = p-begin();    // save index in case of relocation
    if (size()==capacity()) reserve(size()==0?8:2*size()); // make sure we have space
    p = begin()+index;
    move_backward(p,sz-1,p+1); // move each element one position to the right
    *(begin()+index) = val; // "insert" val
    ++sz;
    return p;
}
```

Please note:

- An iterator may not point outside its sequence, so we use pointers, such as elem+sz, for that. That's one reason that allocators are defined in terms of pointers and not iterators.
- When we use reserve(), the elements may be moved to a new area of memory. Therefore, we must remember the index at which the element is to be inserted, rather than the iterator to it. When Vector reallocates its elements, iterators into that Vector become invalid – you can think of them as pointing to the old memory.
- We use the standard-library function move_backward() instead of std::move() to make sure that the last element is the first to be moved. Plain move() would move the first element first, thus overwriting the second before that was moved.
- It's subtleties like these that make us avoid dealing with low-level memory issues whenever we can. Naturally, std::vector – and all other standard-library containers – get that kind of important semantic detail right. That's one reason to prefer the standard library over “home brew.”

For performance reasons, you wouldn't usually use insert() and erase() in the middle of a 100,000-element vector; lists and maps are designed for that (§19.4.2). However, the insert() and erase() operations are available for all vectors, and their performance is unbeatable when you are just moving a few words of data – or even a few dozen words – because modern computers are
