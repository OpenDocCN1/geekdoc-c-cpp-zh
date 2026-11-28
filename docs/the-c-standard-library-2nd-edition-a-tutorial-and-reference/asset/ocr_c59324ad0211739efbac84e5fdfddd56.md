```
std::unordered_map<std::string,float> coll;
...
if (coll.insert(std::make_pair("otto",22.3)).second) {
    std::cout << "OK, could insert otto/22.3" << std::endl;
}
else {
    std::cout << "Oops, could not insert otto/22.3 "
              << ("key otto already exists") << std::endl;
}
```

Note again that when using emplace() to insert a new element by passing the values for its construction, you have to pass two lists of arguments: one for the key and one for the element. The most convenient way to do this is as follows:

```
std::unordered_map<std::string,std::complex<float>> m;
m.emplace(std::piecewise_construct, // pass tuple elements as arguments
          std::make_tuple("hello"), // elements for the key
          std::make_tuple(3.4,7.8)); // elements for the value
```

See Section 5.1.1, page 63, for details of piecewise construction of pairs.

Note again that unordered maps provide another convenient way to insert and set elements with the subscript operator (see Section 7.9.5, page 374).

To remove an element that has a certain value, you simply call erase() :

```
std::unordered_set<Elem> coll;
...
// remove all elements with passed value
coll.erase(value);
```

Note that this member function has a different name than remove() provided for lists (see Section 7.5.2, page 294, for a discussion of remove() ). It behaves differently because it returns the number of removed elements. When called for unordered maps, it returns only 0 or 1.

If an unordered multiset or multimap contains duplicates and you want to remove only the first element of these duplicates, you can't use erase(). Instead, you can code as follows:

```
std::unordered_multimap<Key,T> coll;
...
// remove first element with passed value
auto pos = coll.find(value);
if (pos != coll.end()) {
    coll.erase(pos);
}
}
```

You should use the member function find() here because it is faster than the find() algorithm (see the example in Section 7.3.2 page 277).

When removing elements, be careful not to saw off the branch on which you are sitting. See Section 7.8.2, page 342, for a detailed description of this problem.