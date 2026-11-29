The critical function in the object I/O system is get_obj(), which reads data from an istream and creates class objects based on that data. Assume that the data representing an object on an input stream is prefixed by a string identifying the object's class. The job of get_obj() is to read that string and call a function capable of reading and creating an object of the right class. For example:

```
```cpp
using Pf = Io_obj*(istream&);          // pointer to function returning an Io_obj*

map<string,Pf> io_map;                 // maps strings to creation functions

string get_word(istream& is);          // read a word from is; throw Read_error if the read failed

Io_obj* get_obj(istream& is)
{
    string str = get_word(is);         // read initial word
    if (auto f = io_map[str])          // look up str to get function
        return f(is);                  // call function
    throw Unknown_class{};             // no match for str
}
```
```

The map called io_map holds pairs of name strings and functions that can construct objects of the class with that name.

We could derive class Shape from Io_obj as needed by user():

```
```cpp
class Shape : public Io_obj {
    // ...
};
```
```

However, it would be more interesting (and in many cases more realistic) to use an already defined Shape (§3.2.4) unchanged:

```
```cpp
struct Io_circle : Circle, Io_obj {
    Io_circle(istream&);                    // initialize from input stream
    Io_circle* clone() const { return new Io_circle(*this); }  // use copy constructor
    static Io_obj* new_circle(istream& is) { return new Io_circle(is); } // for io_map
};
```
```

This is an example of how a class can be fitted into a hierarchy using an abstract class with less foresight than would have been required to build it as a node class in the first place (§21.2.2).

The Io_circle(istream&) constructor initializes an object with data from its istream argument. The new_circle() function is the one put into the io_map to make the class known to the object I/O system. For example:

```
```cpp
io_map["Io_circle"]=&Io_circle::new_circle;  // somewhere
```
```

Other shapes are constructed in the same way:

```
```cpp
class Io_triangle : public Triangle, public Io_obj {
    // ...
};

io_map["Io_triangle"]=&Io_triangle::new_triangle;  // somewhere
```
```