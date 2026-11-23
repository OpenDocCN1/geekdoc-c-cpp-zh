
## deque

deque (the abbreviation for *double-ended queue*) is almost identical to *vector*, but is used far less frequently. It is defined in the `<deque>` header file. The principle differences are as follows:

- Elements are not stored contiguously in memory.
- A deque supports true constant-time insertion and removal of elements at both the front and the back (a *vector* supports amortized constant time at just the back).
- A deque provides `push_front()`, `pop_front()`, and `emplace_front()`, which the *vector* omits. Since C++17, `emplace_front()` returns a reference to the inserted element, instead of void.
- A deque does not invalidate iterators when inserting elements at the front or at the back.
- A deque does not expose its memory management scheme via `reserve()` or `capacity()`.

deques are rarely used, as opposed to *vectors*, so they are not further discussed. Consult a Standard Library Reference for a detailed list of all supported methods.

## list

The Standard Library *list* class template, defined in the `<list>` header file, is a standard doubly linked list. It supports constant-time insertion and deletion of elements at any point in the list, but provides slow (linear) time access to individual elements. In fact, the list does not even provide random-access operations like `operator[]`. Only through iterators can you access individual elements.

Most of the *list* operations are identical to those of *vector*, including the constructors, destructor, copying operations, assignment operations, and comparison operations. This section focuses on those methods that differ from those of *vector*.

### Accessing Elements

The only methods provided by a *list* to access elements are `front()` and `back()`, both of which run in constant time. These methods return a reference to the first and last elements in a *list*. All other element access must be performed through iterators.

A *list* supports `begin()`, returning an iterator referring to the first element in the *list*, and `end()`, returning an iterator referring to one past the last element in the *list*. It also supports `cbegin()`, `cend()`, `rbegin()`, `rend()`, `crbegin()`, and `crend()`, similar to a *vector*.

> WARNING *Lists do not provide random access to elements.*

### Iterators

A *list* iterator is bidirectional, not random access like a *vector* iterator. That means that you cannot add and subtract *list* iterators from each other, or perform other pointer arithmetic on them.

For example, if p is a list iterator, you can traverse through the elements of the list by doing ++p or --p, but you cannot use the addition or subtraction operator; p+n and p-n do not work.

### Adding and Removing Elements

A list supports the same add element and remove element methods as a vector, including push_back(), pop_back(), emplace(), emplace_back(), the five forms of insert(), the two forms of erase(), and clear(). Like a deque, it also provides push_front(), emplace_front(), and pop_front(). All these methods (except for clear()) run in constant time, once you've found the correct position. Thus, a list could be appropriate for applications that perform many insertions and deletions from the data structure, but do not need quick index-based element access. And even then, a vector might still be faster. Use a performance profiler to make sure.

### List Size

Like deques, and unlike vectors, lists do not expose their underlying memory model. Consequently, they support size(), empty(), and resize(), but not reserve() or capacity(). Note that the size() method on a list has constant complexity, which is not the case for the size() method on a forward_list (discussed later).

### Special list Operations

A list provides several special operations that exploit its quick element insertion and deletion. This section provides an overview and examples. Consult a Standard Library Reference for a thorough reference of all the methods.

### Splicing

The linked-list characteristics of a list allow it to splice, or insert, an entire list at any position in another list in constant time. The simplest version of this method works as follows:

```cpp
// Store the a words in the main dictionary.
list<string> dictionary{ "aardvark", "ambulance" };
// Store the b words.
list<string> bWords{ "bathos", "balderdash" };
// Add the c words to the main dictionary.
dictionary.push_back( "canticle" );
dictionary.push_back( "consumerism" );
// Splice the b words into the main dictionary.
if ( bWords.empty() ) { // nothing to do
    // an empty list has no end to the last b word.
    // so iteratorB == --cend( bWords );
}
// Iterate up to the spot where we want to insert b words.
auto it = cbegin( dictionary );
for ( ; it != cend( dictionary ); ++it ) {
    if ( *it > *iterLastB ) {
        break;
    }
}
// Add in the b words. This action removes the elements from bWords.
dictionary.splice( it, bWords );
}
```

```cpp
// Print out the dictionary.
for (const auto& word : dictionary) {
    cout << word << endl;
}
```

The result from running this program looks like this:

- aardvark
- ambulance
- bathos
- balderdash
- canticle
- consumerism

There are also two other forms of splice(): one that inserts a single element from another list, and one that inserts a range from another list. Additionally, all forms of splice() are available with either a normal reference or an rvalue reference to the source list.

> WARNING Splicing is destructive to the list passed as an argument; it removes the spliced elements from one list in order to insert them into the other.

### More Efficient Versions of Algorithms

In addition to splice(), a list provides special implementations of several of the generic Standard Library algorithms. The generic forms are covered in Chapter 18. Here, only the specific versions provided by list are discussed.

> NOTE When you have a choice, use the list-specific methods rather than the generic Standard Library algorithms because the former are more efficient. Sometimes you don't have a choice and you must use the list-specific methods; for example, the generic std::sort() algorithm requires RandomAccessIterators, which a list does not provide.

The following table summarizes the algorithms for which list provides special implementations as methods. See Chapter 18 for more details on the algorithms.

| METHOD | DESCRIPTION |
|---|---|
| remove() | Removes certain elements from a list. |
| remove_if() | |
| unique() | Removes duplicate consecutive elements from a list, based on operator== or a user-supplied binary predicate. |
| merge() | Merges two lists. Both lists must be sorted to start, according to operator< or a user-defined comparator. Like splice(), merge() is destructive to the list passed as an argument. |
| `sort()` | Performs a stable sort on elements in a list. |
| `reverse()` | Reverses the order of the elements in a list. |

### list Example: Determining Enrollment

Suppose that you are writing a computer registration system for a university. One feature you might provide is the ability to generate a complete list of enrolled students in the university from lists of the students in each class. For the sake of this example, assume that you must write only a single function that takes a vector of lists of student names (as strings), plus a list of students that have been dropped from their courses because they failed to pay tuition. This method should generate a complete list of all the students in all the courses, without any duplicates, and without those students who have been dropped. Note that students might be in more than one course.

Here is the code for this method, with comments explaining the code. With the power of Standard Library lists, the method is practically shorter than its written description! Note that the Standard Library allows you to “nest” containers: in this case, you can use a vector of lists.

```cpp
// courseStudents is a vector of lists, one for each course. The lists
// contain the students enrolled in those courses. They are not sorted.
// droppedStudents is a list of students who failed to pay their
// tuition and so were dropped from their courses.
//
// The function returns a list of every enrolled (non-dropped) student in
// all the courses.
list<string> getTotalEnrollment(const vector<list<string>>& courseStudents,
                                const list<string>& droppedStudents)
{
    list<string> allStudents;

    // Concatenate all the course lists onto the master list
    for (auto& lst : courseStudents) {
        allStudents.insert(cend(allStudents), cbegin(lst), cend(lst));
    }

    // Sort the master list
    allStudents.sort();

    // Remove duplicate student names (those who are in multiple courses).
    allStudents.unique();

    // Remove students who are on the dropped list.
    // Iterate through the dropped list, calling remove on the
    // master str for each student in the dropped list.
    for (auto& str : droppedStudents) {
        allStudents.remove(str);
    }

    // done!
    return allStudents;
}
```
