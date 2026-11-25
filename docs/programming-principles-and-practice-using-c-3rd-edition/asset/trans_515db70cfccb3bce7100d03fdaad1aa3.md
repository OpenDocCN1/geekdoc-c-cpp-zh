

really good at this kind of copying; see exercise 20. Avoid (linked) lists for representing a list of a few small elements.

## 19.5 An example: a simple text editor

The essential feature of a list is that you can add and remove elements without moving other elements of the list. Let's try a simple example that illustrates that. Consider how to represent the characters of a text document in a simple text editor. The representation should make operations on the document simple and reasonably efficient.

Which operations? Let's assume that a document will fit in your computer's main memory. That way, we can choose any representation that suits us and simply convert it to a stream of bytes when we want to store it in a file. Similarly, we can read a stream of bytes from a file and convert those to our in-memory representation. That decided, we can concentrate on choosing a convenient in-memory representation. Basically, there are five things that our representation must support well:

- Constructing it from a stream of bytes from input
- Inserting one or more characters
- Deleting one or more characters
- Searching for a string
- Generating a stream of bytes for output to a file or a screen

The simplest representation would be a vector<char>. However, to add or delete a character we would have to move every following character in the document. Consider:

> This is he start of a very long document.
> There are lots of ...

We could add the t needed to get

> This is the start of a very long document.
> There are lots of ...

However, if those characters were stored in a single vector<char>, we'd have to move every character from h onward one position to the right. That could be a lot of copying. In fact for a 70,000-character-long document (such as this chapter, counting spaces), we would, on average, have to move 35,000 characters to insert or delete a character. The resulting real-time delay is likely to be noticeable and annoying to users. Consequently, we “break down” our representation into “chunks” so that we can change part of the document without moving a lot of characters around. We represent a document as a list of “lines,” list<Line>, where a Line is a vector<char>. For example:

![](img/6af7720f6819df1efc73b9c641320024_579_0.png)

Now, when we inserted that t, we only had to move the rest of the characters on that line. Furthermore, when we need to, we can add a new line without moving any characters. For example, we could insert This is a new line. after document. to get

```
This is the start of a very long document.
This is a new line.
There are lots of ...
```

All we needed to do was to insert a new “line” in the middle:

![](img/6af7720f6819df1efc73b9c641320024_579_1.png)

The logical reason that it is important to be able to insert new links in a list without moving existing links is that we might have iterators pointing to those links or pointers (and references) pointing to the objects in those links. Such iterators and pointers are unaffected by insertions or deletions of lines. For example, a word processor may keep a vector<list<Line>::iterator> holding iterators to the beginning of every title and subtitle in the current Document:

![](img/6af7720f6819df1efc73b9c641320024_579_2.png)

We can add lines to “paragraph 19.2” without invalidating the iterator to “paragraph 19.3.”

In conclusion, we use a list of lines rather than a vector of lines or a vector of all the characters for both logical and performance reasons. Please note that situations where these reasons apply are rather rare so that the “by default, use vector” rule of thumb still holds. You need a specific reason to prefer a list over a vector – even if you think of your data as a list of elements! See §19.6. A list is a logical concept that you can represent in your program as a (linked) list or as a vector. The closest STL analog to our everyday concept of a list (e.g., a to-do list, a list of groceries, or a schedule) is a sequence, and most sequences are best represented as vectors.

### 19.5.1 Lines

How do we decide what’s a “line” in our document? There are three obvious choices:

- [1] Rely on newline indicators (e.g., “\n”) in user input.
- [2] Somehow parse the document and use some “natural” punctuation (e.g., .(dot)).
- [3] Split any line that grows beyond a given length (e.g., 50 characters) into two.

There are undoubtedly also some less obvious choices. For simplicity, we use alternative 1 here.

We will represent a document in our editor as an object of class Document. Stripped of all refinements, our document looks like this:

```
using Line = vector<char>; // a line is a vector of characters
```

```
struct Document {
    list<Line> line; // a document is a list of lines
    Document() { line.push_back(Line()); }
};
```

Every Document starts out with a single empty line: Document’s constructor makes an empty line and pushes it into the list of lines.

Reading and splitting into lines can be done like this:

```
istream& operator>>(istream& is, Document& d)
{
    for (char ch; is.get(ch); ) {
        d.line.back().push_back(ch); // add the character
        if (ch=='\n')
            d.line.push_back(Line()); // add another line
    }
    if (d.line.back().size())
        d.line.push_back(Line()); // add final empty line
    return is;
}
```

Both vector and list have a member function back() that returns a reference to the last element. To use it, you have to be sure that there really is a last element for back() to refer to – don’t use it on an empty container. That’s why we defined a Document to end with an empty Line. Note that we store every character from input, even the newline characters (“\n”). Storing those newline characters greatly simplifies output, but you have to be careful how you define a character count (just counting characters will give a number that includes space and newline characters).

### 19.5.2 Iteration

If the document was just a vector<char> it would be simple to iterate over it. How do we iterate over a list of lines? Obviously, we can iterate over the list using list<Line>::iterator. However, what if we wanted to visit the characters one after another without any fuss about line breaks? We could provide an iterator specifically designed for our Document:

```
class Text_iterator {
    list<Line>::iterator ln; // keep track of line and character position within a line
    Line::iterator pos;
public:
    Text_iterator(list<Line>::iterator ll, Line::iterator pp)
    // ll line is character position pp
    :ln(ll), pos(pp) { }

    char& operator*() { return *pos; }
    Text_iterator& operator++();
    bool operator==(const Text_iterator& other) const
    { return ln==other.ln && pos==other.pos; }
    bool operator!=(const Text_iterator& other) const
    { return !(*this==other); }
};

Text_iterator& Text_iterator::operator++()
{
    ++pos; // proceed to next character
    if (pos==ln->end()) {
        ++ln; // proceed to next line
        pos = ln->begin(); // bad if ln==line.end(); so make sure it isn't
    }
    return *this;
}
```

To make Text_iterator useful, we need to equip class Document with conventional begin() and end() functions:

```
struct Document {
    list<Line> line;

    Text_iterator begin()
    // first character of first line
    { return Text_iterator(line.begin(), line.begin()->begin()); }

    Text_iterator end()
    // one beyond the last character of the last line
    {
        auto last = line.end();
        --last; // we know that the document is not empty
        return Text_iterator(last, (*last).end());
    }
};
```

We can now iterate over the characters of a document like this:

```
void print(Document& d)
{
    for (auto p : d)
        cout << p;
}
```

Presenting the document as a sequence of characters is useful for many things, but usually we traverse a document looking for something more specific than a character. For example, here is a piece of code to delete line n:

```
void erase_line(Document& d, int n)
{
    if ((0<=n && n<d.line.size()))
        return;
    auto p = d.line.begin();
    advance(p,n);
    d.line.erase(p);
}
```

A call advance(p,n) moves an iterator p n elements forward; advance() is a standard-library function, but we could have implemented it ourselves like this:

```
template<Forward_iterator Iter>
void advance(Iter& p, int n)
{
    while (0<n) {
        ++p;
        --n;
    }
}
```

Note that advance() can be used to simulate subscripting. In fact, for a vector called v, p=v.begin(); advance(p,n); *p=v is roughly equivalent to v[n]=x. Note that “roughly” means that advance() laboriously moves past the first n–1 elements one by one, whereas the subscript goes straight to the nth element. For a list, we have to use the laborious method. It’s a price we have to pay for the more flexible layout of the elements of a list.

For an iterator that can move both forward and backward, such as the iterator for list, a negative argument to the standard-library advance() will move the iterator backward. For an iterator that can handle subscripting, such as the iterator for a vector, std::advance() will go directly to the right element rather than slowly moving along using ++. Clearly, the standard-library advance() is a bit smarter than ours. That’s worth noting: typically, the standard-library facilities have had more care and time spent on them than we could afford, so prefer the standard facilities to “home brew.”

TRY THIS Rewrite advance() so that it will “go backward” when you give it a negative argument.

