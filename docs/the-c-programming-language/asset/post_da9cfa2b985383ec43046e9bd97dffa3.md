
![](img/5a770be110e10d07c9c365ae98349a20_117_0.png)

In the example, sort() sorts the sequence defined by the pair of iterators vec.begin() and vec.end() – which just happens to be all the elements of a vector. For writing (output), you need only to specify the first element to be written. If more than one element is written, the elements following that initial element will be overwritten. Thus, to avoid errors, list must have at least as many elements as there are unique values in vec.

If we wanted to place the unique elements in a new container, we could have written:

```cpp
list<Entry> f(vector<Entry>& vec)
{
    list<Entry> res;
    sort(vec.begin(),vec.end());
    unique_copy(vec.begin(),vec.end(),back_inserter(res)); // append to res
    return res;
}
```

A back_inserter() adds elements at the end of a container, extending the container to make room for them (§3.2.2). Thus, the standard containers plus back_inserter()s eliminate the need to use error-prone, explicit C-style memory management using realloc() (§31.5.1). The standard-library list has a move constructor (§3.3.2, §17.5.2) that makes returning res by value efficient (even for lists of thousands of elements).

If you find the pair-of-iterators style of code, such as sort(vec.begin(),vec.end()), tedious, you can define container versions of the algorithms and write sort(vec) (§4.5.6).

### 4.5.1 Use of Iterators

When you first encounter a container, a few iterators referring to useful elements can be obtained; begin() and end() are the best examples of this. In addition, many algorithms return iterators. For example, the standard algorithm find looks for a value in a sequence and returns an iterator to the element found.

```cpp
bool has_c(const string& s, char c) // does s contain the character c?
{
    auto p = find(s.begin(),s.end(),c);
    if (p!=s.end())
        return true;
    else
        return false;
}
```

Like many standard-library search algorithms, find returns end() to indicate “not found.” An equivalent, shorter, definition of has_c() is:

```cpp
bool has_c(const string& s, char c)  // does s contain the character c?
{
    return find(s.begin(),s.end(),c)!=s.end();
}
```

A more interesting exercise would be to find the location of all occurrences of a character in a string. We can return the set of occurrences as a vector of string iterators. Returning a vector is efficient because vector provides move semantics (§3.3.1). Assuming that we would like to modify the locations found, we pass a non-const string:

```cpp
vector<string::iterator> find_all(string& s, char c)  // find all occurrences of c in s
{
    vector<string::iterator> res;
    for (auto p = s.begin(); p!=s.end(); ++p)
        if (*p==c)
            res.push_back(p);
    return res;
}
```

We iterate through the string using a conventional loop, moving the iterator p forward one element at a time using ++ and looking at the elements using the dereference operator *. We could test find_all() like this:

```cpp
void test()
{
    string m ("Mary had a little lamb");
    for (auto p : find_all(m,'a'))
        if (*p=='a')
            cerr << "a bug!\n";
}
```

That call of find_all() could be graphically represented like this:

![](img/5a770be110e10d07c9c365ae98349a20_118_0.png)

Iterators and standard algorithms work equally on every standard container for which their use makes sense. Consequently, we could generalize find_all():

```cpp
template<typename C, typename V>
vector<C::iterator> find_all(C& c, V v)  // find all occurrences of v in c
{
    vector<C::iterator> res;
    for (auto p = c.begin(); p!=c.end(); ++p)
        if (*p==v)
            res.push_back(p);
    return res;
}
```

The typename is needed to inform the compiler that C’s iterator is supposed to be a type and not a value of some type, say, the integer 7. We can hide this implementation detail by introducing a type alias (§3.4.5) for Iterator:

```cpp
template<typename T>
using Iterator = typename T::iterator;

template<typename C, typename V>
vector<Iterator<C>> find_all(C& c, V v)   // find all occurrences of v in c
{
    vector<Iterator<C>> res;
    for (auto p = c.begin(); p!=c.end(); ++p)
        if (*p==v)
            res.push_back(p);
    return res;
}
```

We can now write:

```cpp
void test()
{
    string m {"Mary had a little lamb"};
    for (auto p : find_all(m,'a'))    // p is a string::iterator
        if (*p!='a')
            cerr << "string bug\n";

    list<double> ld = {1.1, 2.2, 3.3, 1.1};
    for (auto p : find_all(ld,1.1))
        if (*p!=1.1)
            cerr << "list bug\n";

    vector<string> vs = {"red","blue","green","green","orange","green"};
    for (auto p : find_all(vs,"green"))
        if (*p!="green")
            cerr << "vector bug\n";

    for (auto p : find_all(vs,"green"))
        *p = "vert";
}
```

Iterators are used to separate algorithms and containers. An algorithm operates on its data through iterators and knows nothing about the container in which the elements are stored. Conversely, a container knows nothing about the algorithms operating on its elements; all it does is to supply iterators upon request (e.g., begin() and end()). This model of separation between data storage and algorithm delivers very general and flexible software.

### 4.5.2 Iterator Types

What are iterators really? Any particular iterator is an object of some type. There are, however, many different iterator types, because an iterator needs to hold the information necessary for doing its job for a particular container type. These iterator types can be as different as the containers and the specialized needs they serve. For example, a vector's iterator could be an ordinary pointer, because a pointer is quite a reasonable way of referring to an element of a vector:

![](img/5a770be110e10d07c9c365ae98349a20_120_0.png)

Alternatively, a vector iterator could be implemented as a pointer to the vector plus an index:

![](img/5a770be110e10d07c9c365ae98349a20_120_1.png)

Using such an iterator would allow range checking.

A list iterator must be something more complicated than a simple pointer to an element because an element of a list in general does not know where the next element of that list is. Thus, a list iterator might be a pointer to a link:

![](img/5a770be110e10d07c9c365ae98349a20_120_2.png)

What is common for all iterators is their semantics and the naming of their operations. For example, applying ++ to any iterator yields an iterator that refers to the next element. Similarly, * yields the element to which the iterator refers. In fact, any object that obeys a few simple rules like these is an iterator (§33.1.4). Furthermore, users really need to know the type of a specific iterator; each container “knows” its iterator types and makes them available under the conventional names iterator and const_iterator. For example, list<Entry>::iterator is the general iterator type for list<Entry>. We rarely need to worry about the details of how that type is defined.

### 4.5.3 Stream Iterators

Iterators are a general and useful concept for dealing with sequences of elements in containers. However, containers are not the only place where we find sequences of elements. For example, an input stream produces a sequence of values, and we write a sequence of values to an output stream. Consequently, the notion of iterators can be usefully applied to input and output.

To make an ostream iterator, we need to specify which stream will be used and the type of objects written to it. For example:

```cpp
ostream_iterator<string> oo (cout); // write strings to cout
```

The effect of assigning to *oo is to write the assigned value to cout. For example:

```cpp
int main()
{
    *oo = "Hello, "; // meaning cout<<"Hello, "
    *++oo;
    *oo = "world\n"; // meaning cout<<"world\n"
}
```

This is yet another way of writing the canonical message to standard output. The ++oo is done to mimic writing into an array through a pointer.

Similarly, an istream_iterator is something that allows us to treat an input stream as a read-only container. Again, we must specify the stream to be used and the type of values expected:

```cpp
istream_iterator<string> ii (cin);
```

Input iterators are used in pairs representing a sequence, so we must provide an istream_iterator to indicate the end of input. This is the default istream_iterator:

```cpp
istream_iterator<string> eos ();
```

Typically, istream_iterators and ostream_iterators are not used directly. Instead, they are provided as arguments to algorithms. For example, we can write a simple program to read a file, sort the words read, eliminate duplicates, and write the result to another file:

```cpp
int main()
{
    string from, to;
    cin >> from >> to; // get source and target file names
    ifstream is (from); // input stream for file "from"
    istream_iterator<string> ii (is); // input iterator for stream
    istream_iterator<string> eos (); // input sentinel
    ofstream os (to); // output stream for file "to"
    ostream_iterator<string> oo (os,"\n"); // output iterator for stream
    vector<string> b (ii,eos); // b is a vector initialized from input [ii:eos)
    sort(b.begin(),b.end()); // sort the buffer
    unique_copy(b.begin(),b.end(),oo); // copy buffer to output, discard replicated values
    return !is.eof() || !os; // return error state (§2.2.1, §38.3)
}
```

An ifstream is an istream that can be attached to a file, and an ofstream is an ostream that can be attached to a file. The ostream_iterator's second argument is used to delimit output values.

Actually, this program is longer than it needs to be. We read the strings into a vector, then we sort() them, and then we write them out, eliminating duplicates. A more elegant solution is not to
