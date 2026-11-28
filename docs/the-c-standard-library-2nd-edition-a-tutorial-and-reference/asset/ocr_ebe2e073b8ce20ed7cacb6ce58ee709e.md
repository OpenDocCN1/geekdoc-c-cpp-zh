The loop continues as long as pos has not reached the end of the container elements:

```
pos != coll.end()
```

Here, pos is compared with a so-called past-the-end iterator, which represents the position right behind the last element. While the loop runs the increment operator, ++pos navigates the iterator pos to the next element.

All in all, pos iterates from the first element, element-by-element, until it reaches the end (Figure 6.5). If the container has no elements, the loop does not run, because coll.begin() would equal coll.end().

![](bbox=[0.24, 0.27, 0.75, 0.41])

# Figure 6.5. Iterator pos Iterating over Elements of a List

In the body of the loop, the expression *pos represents the current element. In this example, it is written to the standard output cout, followed by a space character. You can't modify the elements, because a const_iterator is used. Thus, from the iterator's point of view, the elements are constant. However, if you use a nonconstant iterator and the type of the elements is nonconstant, you can change the values. For example:

```
// make all characters in the list uppercase
list<char>::iterator pos;
for (pos = coll.begin(); pos != coll.end(); ++pos) {
    *pos = toupper(*pos);
}
```

If we use iterators to iterate over the elements of (unordered) maps and multimaps, pos would again refer to key/value pairs. Thus, the expression

```
pos->second
```

would yield the second part of the key/value pair, which is the value of the element, whereas

```
pos->first
```

would yield its (constant) key.

# ++pos versus pos++

Note that the preincrement operator (prefix ++) is used here to move the iterator to the next element. The reason is that it might have better performance than the postincrement operator. The latter internally involves a temporary object because it must return the old position of the iterator. For