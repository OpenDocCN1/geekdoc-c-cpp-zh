

We use this kind of test systematically with STL algorithms.
Because the standard library provides a list, we won't go further into the implementation here. Instead, we'll have a brief look at what lists are good for (see exercises 12–14 if you are interested in list implementation details).

## 20.5 Generalizing vector yet again

Obviously, from the examples in §20.3–4, the standard library vector has an iterator member type and begin() and end() member functions (just like std::list). However, we did not provide those for our vector in Chapter 19. What does it really take for different containers to be used more or less interchangeably in the STL generic programming style presented in §20.3? First, we'll outline the solution (ignoring allocators to simplify) and then explain it:

```
template<class T> class vector {
public:
    typedef unsigned long size_type;
    typedef T value_type;
    typedef T* iterator;
    typedef const T* const_iterator;

    // ...

    iterator begin();
    const_iterator begin() const;
    iterator end();
    const_iterator end() const;

    size_type size();

    // ...
};
```

A typedef creates an alias for a type; that is, for our vector, iterator is a synonym, another name, for the type we chose to use as our iterator: T*. Now, for a vector called v, we can write

```
vector<int>::iterator p = find(v.begin(), v.end(),32);
```

and

```
for (vector<int>::size_type i = 0; i<v.size(); ++i) cout << v[i] << '\n';
```

The point is to write that, we don't actually have to know what types are named by `iterator` and `size_type`. In particular, the code above, because it is expressed in terms of `iterator` and `size_type`, will work with vectors where `size_type` is not an `unsigned long` (as it is not on many embedded systems processors) and where `iterator` is not a plain pointer, but a class (as it is on most popular C++ implementations).

The standard defines `list` and the other standard containers similarly. For example:

```
template<class Elem> class list {
    public:
        class Link;
        typedef unsigned long size_type;
        typedef Elem value_type;
        class iterator; // see §20.4.2
        class const_iterator; // like iterator,
                            // but not allowing writes to elements

    // ...

    iterator begin();
    const_iterator begin() const;
    iterator end();
    const_iterator end() const;

    size_type size();

    // ...
};

```

That way, we can write code that does not care whether it uses a `list` or a `vector`. All the standard library algorithms are defined in terms of these member type names, such as `iterator` and `size_type`, so that they don't unnecessarily depend on the implementations of containers or exactly which kind of container they operate on (see Chapter 21).

## 20.6 An example: a simple text editor

The essential feature of a list is that you can add and remove elements without moving other elements of the list. Let's try a simple example that illustrates that. Consider how to represent the characters of a text document in a simple text editor. The representation should make operations on the document simple and reasonably efficient.

Which operations? Let's assume that a document will fit in your computer's main memory. That way, we can choose any representation that suits us and simply convert it to a stream of bytes when we want to store it in a file. Similarly, we can read a stream of bytes from a file and convert those to our in-memory representation. That decided, we can concentrate on choosing a convenient in-memory representation. Basically, there are five things that our representation must support well:

- Constructing it from a stream of bytes from input
- Inserting one or more characters
- Deleting one or more characters
- Searching for a string
- Generating a stream of bytes for output to a file or a screen

The simplest representation would be a vector<char>. However, to add or delete a character we would have to move every following character in the document. Consider:

> **This is The start of a very long document.**
> **There are lots of ...**

We could add the t needed to get

> **This is the start of a very long document.**
> **There are lots of ...**

However, if those characters were stored in a single vector<char>, we'd have to move every character from h onward one position to the right. That could be a lot of copying. In fact, for a 70,000-character-long document (such as this chapter, counting spaces), we would on average have to move 35,000 characters to insert or delete a character. The resulting real-time delay is likely to be noticeable and annoying to users. Consequently, we “break down” our representation into “chunks” so that we can change part of the document without moving a lot of characters around. We represent a document as a list of “lines,” list<Line>, where a Line is a vector<char>. For example:

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_734_0.png)

Now, when we inserted that t, we only had to move the rest of the characters on that line. Furthermore, when we need to, we can add a new line without moving any characters. For example, we could insert “This is a new line.” after “document.” to get

```
This is the start of a very long document.
This is a new line.
There are lots of . . .
```

All we needed to do was to insert a new “line” in the middle:

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_735_0.png)

The logical reason that it is important to be able to insert new links in a list without moving existing links is that we might have iterators pointing to those links or pointers (and references) pointing to the objects in those links. Such iterators and pointers are unaffected by insertions or deletions of lines. For example, a word processor may keep a `vector<list<line>::iterator>` holding iterators to the beginning of every title and subtitle in the current Document:

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_735_1.png)

We can add lines to “paragraph 20.2” without invalidating the iterator to “paragraph 20.3.”

In conclusion, we use a list of lines rather than a `vector` of lines or a `vector` of all the characters for both logical and performance reasons. Please note that situations where these reasons apply are rather rare so that the “by default, use `vector`” rule of thumb still holds. You need a specific reason to prefer a `list` over a `vector` – even if you think of your data as a list of elements! (See §20.7.) A list is a logical concept that you can represent in your program as a (linked) list or as a vector. The closest STL analog to our everyday concept of a list (e.g., a to-do list, a list of groceries, or a schedule) is a sequence, and most sequences are best represented as vectors.

### 20.6.1 Lines

How do we decide what's a "line" in our document? There are three obvious choices:

- 1. Rely on newline indicators (e.g., "\n") in user input.
- 2. Somehow parse the document and use some "natural" punctuation (e.g., .-).
- 3. Split any line that grows beyond a given length (e.g., 50 characters) into two.

There are undoubtedly also some less obvious choices. For simplicity, we use alternative 1 here.

We will represent a document in our editor as an object of class Document. Stripped of all refinements, our document type looks like this:

```
typedef vector<char> Line; // a line is a vector of characters

struct Document {
    list<Line> line; // a document is a list of lines
    // line[i] is the ith line
    Document() { line.push_back(Line()); }
};
```

Every Document starts out with a single empty line: Document's constructor makes an empty line and pushes it into the list of lines.

Reading and splitting into lines can be done like this:

```
istream& operator>>(istream& is, Document& d)
{
    char ch;
    while (is>>ch) {
        d.line.back().push_back(ch); // add the character
        if (ch=='\n')
            d.line.push_back(Line()); // add another line
    }
    return is;
}
```

