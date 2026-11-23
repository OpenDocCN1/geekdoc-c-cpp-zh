
MoveableClass() {
    println("Default constructor");
}
MoveableClass(const MoveableClass& src) {
    println("Copy constructor");
}
MoveableClass(MoveableClass&& src) noexcept {
    println("Move constructor");
}
MoveableClass& operator=(const MoveableClass& rhs) {
    println("Copy assignment operator");
    return *this;
}
MoveableClass& operator=(MoveableClass&& rhs) noexcept {
    println("Move assignment operator");
    return *this;
}
};

The constructors and assignment operators are not doing anything useful here, except printing a message to make it easy to see which one is being called. Now that you have this class, you can define a vector and store a few MoveableClass instances in it as follows:

```
vector<MoveableClass> vecSource;
MoveableClass mc;
vecSource.push_back(mc);
vecSource.push_back(mc);
```

The output could be as follows. The numbers behind each line are not part of the output but are added to make it easier for the upcoming discussion to refer to specific lines.

- Default constructor // [1]
- Copy constructor // [2]
- Copy constructor // [3]
- Move constructor // [4]

The second line of code creates a MoveableClass instance by using the default constructor, [1]. The first push_back() call triggers the copy constructor to copy mc into the vector, [2]. After this operation, the vector has space for one element, the first copy of mc. Note that this discussion is based on the growth strategy and the initial size of a vector as implemented by Microsoft Visual C++ 2022. The C++ standard does not specify the initial capacity of a vector or its growth strategy, so the output can be different with different compilers.

The second push_back() call triggers the vector to resize itself, to allocate space for the second element. This resizing causes the move constructor to be called to move every element from the old vector to the new resized vector, [4]. The copy constructor is triggered to copy mc a second time into the vector, [3]. The order of moving and copying is undefined, so [3] and [4] could be reversed.

You can create a new vector called vecOne that contains a copy of the elements from vecSource as follows:

```
vector<MoveableClass> vecOne { cbegin(vecSource), cend(vecSource) };
```

Without using move_iterators, this code triggers the copy constructor two times, once for every element in vecSource:

```
Copy constructor
Copy constructor
```

By using std::make_move_iterator() to create move_iterators, the move constructor of MoveableClass is called instead of the copy constructor:

```
vector<MoveableClass> vecTwo { make_move_iterator(begin(vecSource)),
make_move_iterator(end(vecSource)) };
```

This generates the following output:

```
Move constructor
Move constructor
```

You can also use class template argument deduction (CTAD) with move_iterator:

```
vector<MoveableClass> vecTwo { move_iterator { begin(vecSource) },
move_iterator { end(vecSource) } };
```

> WARNING Remember that you should no longer use an object once it has been moved to another object.

## RANGES

The iterator support of the C++ Standard Library allows algorithms to work independently of the actual containers, as they abstract away the mechanism to navigate through the elements of a container. As you’ve seen in all iterator examples up to now, most algorithms need an iterator pair consisting of a begin iterator that refers to the first element in the sequence, and an end iterator referring to one past the last element in the sequence. This makes it possible for algorithms to work on all kinds of containers, but it’s a bit cumbersome to always have to provide two iterators to specify a sequence of elements and to make sure you don’t provide mismatching iterators. Ranges provided by the ranges library are an abstraction layer on top of iterators, eliminating mismatching iterator errors, and adding extra functionality such as allowing range adapters to lazily filter and transform underlying sequences of elements. The ranges library, defined in <ranges>, consists of the following major components:

- Ranges: A range is a concept (see Chapter 12) defining the requirements for a type that allows iteration over its elements. Any data structure that supports begin() and end() is a valid range. For example, std::array, vector, string_view, span, fixed-size C-style arrays, and so on, are all valid ranges.

- Constrained algorithms: Chapters 16 and 20 discuss the available Standard Library algorithms accepting iterator pairs to perform their work. For most of these algorithms there are equivalent range-based and constrained variants that accept iterator pairs or ranges.

- > **Projection:** A lot of the constrained algorithms accept a projection callback. This callback is called for each element in the range and can transform an element to some other value before it is passed to the algorithm.

- > **Views:** A view can be used to transform or filter the elements of an underlying range. Views can be composed together to form pipelines of operations to be applied to a range.

- > **Factories:** A range factory is used to construct a view that produces values on demand.

Iteration over the elements in a range can be done with iterators that can be ranged with accessors such as `ranges::begin()`, `end()`, `rbegin()`, and so on. Ranges also support `ranges::empty()`, `data()`, `cdata()`, and `size()`. The latter returns the number of elements in a range but works only if the size can be retrieved in constant time. Otherwise, use `std::distance()` to calculate the number of elements between a begin and end iterator of a range. All these accessors are not member functions but stand-alone free functions, all requiring a range as argument.

Additionally, `std::format()`, `print()`, and `println()` have full support for formatting and printing ranges, as is demonstrated by numerous examples throughout this section.

### Constrained Algorithms

The `std::sort()` algorithm is an example of an algorithm that requires a sequence of elements specified as a begin and end iterator. Algorithms are introduced in Chapter 16 and discussed in detail in Chapter 20. The `sort()` algorithm is straightforward to use. For example, the following code sorts all the elements of a vector:

```
vector data { 33, 11, 22 };
sort(begin(data), end(data));
```

This code sorts all the elements in the data container, but you have to specify the sequence as a begin/end iterator pair. Wouldn't it be nicer to more accurately describe in your code what you really want to do? That's where the range-based and constrained algorithms, simply called constrained algorithms in this book, come in. These algorithms live in the `std::ranges` namespace and are defined in the same header file as the corresponding unconstrained variants. With those, you can simply write the following:

```
ranges::sort(data);
```

This code clearly describes your intent, that is, sorting all elements of the `data` container. Since you are not specifying iterators anymore, these constrained algorithms eliminate the possibility of accidentally supplying mismatching begin and end iterators. The constrained algorithms have proper type constraints (see Chapter 12) for their template type parameters. This allows compilers to provide clearer error messages in case you supply a container to a constrained algorithm that does not provide the type of iterator the algorithm requires. For example, calling the `ranges::sort()` algorithm on an `std::list` will result in a compiler error stating more clearly that `sort()` requires a random-access range, which `list` isn't. Similar to iterators, you have input-, output-, forward-, bidirectional-, random-access-, and contiguous ranges, with corresponding concepts such as `ranges::contiguous_range`, `ranges::random_access_range`, and so on.

> NOTE. Most Standard Library algorithms, introduced in Chapter 16 and discussed in detail in Chapter 20, have constrained equivalents in the std::ranges namespace. It's recommended to always use these constrained algorithms, if possible, as the compiler can provide better error messages when such algorithms are used with the wrong types, thanks to their type constraints.

### Projection

A lot of the constrained algorithms have a projection parameter, a callback used to transform each element before it is handed over to the algorithm. Let's look at an example. Suppose you have a simple class representing a person:

```
class Person
{
public:
    explicit Person(string first, string last)
        : m_firstName{ move(first) }, m_lastName{ move(last) } { }

    const string& getFirstName() const { return m_firstName; }
    const string& getLastName() const { return m_lastName; }

private:
    string m_firstName;
    string m_lastName;
};
```

The following code stores a couple of Person objects in a vector:

```
vector<Person> { Person{ "John", "White" }, Person{ "Chris", "Blue" } };
```

Since the Person class does not implement operator<, you cannot sort this vector using the normal std::sort() algorithm, as it compares elements using operator<. So, the following does not compile:

```
sort(begin(persons), end(persons)); // Error: does not compile.
```

Switching to the constrained ranges::sort() algorithm doesn't help much at first sight. The following still doesn't compile as the algorithm still doesn't know how to compare elements in the range:

```
ranges::sort(persons); // Error: does not compile.
```

However, you can sort persons based on their first name, by specifying a projection function for the sort algorithm to project each person to their first name. The projection parameter is the third one, so we have to specify the second parameter as well, which is the comparator to use, by default std::ranges::less. In the following call, the {} specifies to use the default comparator, and the projection function is specified as a lambda expression, see upcoming note.

```
ranges::sort(persons, {}, [](const Person& person) { return person.getFirstName(); });
```

Or even shorter:

```
ranges::sort(persons, {}, &Person::getFirstName);
```
