
| "Almost containers" | |
|---|---|
| T[n] built-in array | no size() or other member functions; prefer a container, such as vector, string, or array, over a built-in array when you have a choice |
| string | holds only characters but provides operations useful for text manipulation, such as concatenation (+ and +=); prefer the standard string to other strings |
| valarray | a numerical vector with vector operations, but with many restrictions to encourage high-performance implementations; use only if you do a lot of vector arithmetic |

In addition, many people and many organizations have produced containers that meet the standard container requirements, or almost so do.

If in doubt, use vector. Unless you have a solid reason not to, use vector.

### 20.10.1 Iterator categories

We have talked about iterators as if all iterators are interchangeable. They are interchangeable if you do only the simplest operations, such as traversing a sequence once reading each value once. If you want to do more, such as iterating backward or subscripting, you need one of the more advanced iterators.

| Iterator categories | |
|---|---|
| input iterator | We can iterate forward using ++ and read element values using *. This is the kind of iterator that istream offers; see §21.7.2. If (*p).m is valid, p->m can be used as a shorthand. |
| output iterator | We can iterate forward using ++ and write element values using *. This is the kind of iterator that ostream offers; see §21.7.2. |
| forward iterator | We can iterate forward repeatedly using ++ and read and write (unless the elements are const, of course) element values using *. If (*p).m is valid, p->m can be used as a shorthand. |
| bidirectional iterator | We can iterate forward (using ++) and backward (using --) and read and write (unless the elements are const) element values using *. This is the kind of iterator that list, map, and set offer. If (*p).m is valid, p->m can be used as a shorthand. |

### Iterator categories (continued)

**random-access iterator** We can iterate forward (using `++`) and backward (using `--`) and read and write (unless the elements are `const`) element values using `*` or `[]`. We can subscript and add an integer to a random-access iterator using `+` and subtract an integer using `-`. We can find the distance between two random access iterators to the same sequence by subtracting one from the other. This is the kind of iterator that **vector** offers. If `(*p).m` is valid, `p->m` can be used as a shorthand.

From the operations offered, we can see that wherever we can use an output iterator or an input iterator, we can use a forward iterator. A bidirectional iterator is also a forward iterator and a random-access iterator is also a bidirectional iterator. Graphically, we can represent the iterator categories like this:

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_752_0.png)

Note that since the iterator categories are not classes, this hierarchy is not a class hierarchy implemented using derivation.

## Drill

- 1. Define an array of `int`s with the ten elements { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 }.
- 2. Define a `vector<int>` with those ten elements.
- 3. Define a `list<int>` with those ten elements.
- 4. Define a second array, vector, and list, each initialized as a copy of the first array, vector, and list, respectively.
- 5. Increase the value of each element in the array by 2; increase the value of each element in the vector by 3; increase the value of each element in the list by 5.
- 6. Write a simple copy() operation,

  template<class Iter1, class Iter2> copy(Iter1 f1, Iter1 e1, Iter2 f2);

  that copies [f1,e1) to [f2,f2+(e1-f1)) just like the standard library copy function. Note that if f1==e1 the sequence is empty, so that there is nothing to copy.
- 7. Use your copy() to copy the array into the vector and to copy the list into the array.
- 8. Use the standard library find() to see if the vector contains the value 3 and print out its position if it does; use find() to see if the list contains the value 27 and print out its position if it does. The “position” of the first element is 0, the position of the second element is 1, etc. Note that if find() returns the end of the sequence, the value wasn’t found.

Remember to test after each step.

## Review

- 1. Why does code written by different people look different? Give examples.
- 2. What are simple questions we ask of data?
- 3. What are a few different ways of storing data?
- 4. What basic operations can we do to a collection of data items?
- 5. What are some ideals for the way we store our data?
- 6. What is an STL sequence?
- 7. What is an STL iterator? What operations does it support?
- 8. How do you move an iterator to the next element?
- 9. How do you move an iterator to the previous element?
- 10. What happens if you try to move an iterator past the end of a sequence?
- 11. What kinds of iterators can you move to the previous element?
- 12. Why is it useful to separate data from algorithms?
- 13. What is the STL?
- 14. What is a linked list? How does it fundamentally differ from a vector?
- 15. What is a link (in a linked list)?
- 16. What does insert() do? What does erase() do?
- 17. How do you know if a sequence is empty?
- 18. What operations does an iterator for a list provide?
- 19. How do you iterate over a container using the STL?
- 20. When would you use a string rather than a vector?
- 21. When would you use a list rather than a vector?
- 22. What is a container?
- 23. What should begin() and end() do for a container?
- 24. What containers does the STL provide?
- 25. What is an iterator category? What kinds of iterators does the STL offer?
- 26. What operations are provided by a random-access iterator, but not a bi-directional iterator?

## Terms

| algorithm | empty sequence | sequence |
|---|---|---|
| array container | end() | singly-linked list |
| begin() | erase() | size_type |
| container | insert() | STL |
| contiguous | iteration | typedef |
| doubly-linked list | iterator | value_type |
| element | linked list | |

## Exercises

- 1. If you haven't already, do all **Try this** exercises in the chapter.
- 2. Get the Jack-and-Jill example from §20.1.2 to work. Use input from a couple of small files to test it.
- 3. Look at the palindrome examples (§18.6); redo the Jack-and-Jill example from §20.1.2 using that variety of techniques.
- 4. Find and fix the errors in the Jack-and-Jill example from §20.3.1 by using STL techniques throughout.
- 5. Define an input and an output operator (>> and <<) for **vector**.
- 6. Write a find-and-replace operation for **Documents** based on §20.6.2.
- 7. Find the lexicographical last string in an unsorted **vector<string>**.
- 8. Define a function that counts the number of characters in a **Document**.
- 9. Define a program that counts the number of words in a **Document**. Provide two versions: one that defines "word" as "a whitespace-separated sequence of characters" and one that defines "word" as "a sequence of consecutive alphabetic characters". For example, with the former definition, alpha.numeric and as12b are both single words, whereas with the second definition they are two words.
- 10. Define a version of the word-counting program where the user can specify the set of whitespace characters.
- 11. Given a **list<int>** as a (by-reference) parameter, make a **vector<double>** and copy the elements of the list into it. Verify that the copy was complete and correct. Then print the elements sorted in order of increasing value.
- 12. Complete the definition of list from §20.4.1–2 and get the **high()** example to run. Allocate a **Link** to represent one past the end.
- 13. We don't really need a "real" one-past-the-end **Link** for a **list**. Modify your solution to the previous exercise to use 0 to represent a pointer to the (nonexistent) one-past-the-end **Link** (list<Elem*>::end()); that way, the size of an empty list can be equal to the size of a single pointer.
- 14. Define a singly-linked list, **slist**, in the style of **std::list**. Which operations from **list** could you reasonably eliminate from **slist** because it doesn't have back pointers?
