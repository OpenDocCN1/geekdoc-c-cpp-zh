When using `emplace()` to insert a new element by passing the values for its construction, you have to pass two lists of arguments: one for the key and one for the element. The most convenient way to do this is as follows:
`std::map<std::string, std::complex<float>> m;`
`m.emplace(std::piecewise_construct,` `// pass tuple elements as arguments`
`std::make_tuple("hello"),` `// elements for the key`
`std::make_tuple(3.4,7.8));` `// elements for the value`
**See Section 5.1.1, page 63**, for details of piecewise construction of pairs.

To remove an element that has a certain value, you simply call `erase()`:
`std::map<std::string,float> coll;`
`...`
`// remove all elements with the passed key`
`coll.erase(key);`
This version of `erase()` returns the number of removed elements. When called for maps, the return value of `erase()` can only be 0 or 1.

If a multimap contains duplicates and you want to remove only the first element of these duplicates, you can’t use `erase()`. Instead, you could code as follows:
`std::multimap<std::string,float> coll;`
`...`
`// remove first element with passed key`
`auto pos = coll.find(key);`
`if (pos != coll.end()) {`
`coll.erase(pos);`
`}`

You should use the member function `find()` instead of the `find()` algorithm here because it is faster (see an example with the `find()` algorithm in **Section 7.3.2, page 277**). However, you can’t use the `find()` member functions to remove elements that have a certain value instead of a certain key. **See Section 7.8.2, page 335**, for a detailed discussion of this topic.

When removing elements, be careful not to saw off the branch on which you are sitting. There is a big danger that you will remove an element to which your iterator is referring. For example:
`std::map<std::string,float> coll;`
`...`
`for (auto pos = coll.begin(); pos != coll.end(); ++pos) {`
`if (pos->second == value) {`
`coll.erase(pos);` `// RUNTIME ERROR !!!`
`}`
`}`
Calling `erase()` for the element to which you are referring with pos invalidates pos as an iterator of coll. Thus, if you use pos after removing its element without any reinitialization, all bets are off. In fact, calling ++pos results in undefined behavior.