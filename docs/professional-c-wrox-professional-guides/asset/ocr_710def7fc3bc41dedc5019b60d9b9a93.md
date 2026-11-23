```
dictionary.push_back("canticle");
dictionary.push_back("consumerism");
// Create another list, of the b words.
bWords.push_back("bathos");
bWords.push_back("balderdash");
// splice the b words into the main dictionary.
if (bWords.size() > 0) {
  // Get an iterator to the last b word.
  auto iteratorLastB = --(bWords.end());
  // Iterate up to the spot where we want to insert bs.
  list<string>::iterator it;
  for (it = dictionary.begin(); it != dictionary.end(); ++it) {
    if (*it > *iteratorLastB)
      break;
  }
  // Add in the bwords. This action removes the elements from bWords.
  dictionary.splice(it, bWords);
}
// print out the dictionary
for (auto it = dictionary.cbegin(); it != dictionary.cend(); ++it) {
  cout << *it << endl;
}
```

Code snippet from ListSplice\ListSplice.cpp

The result from running this program looks like this:

+   aardvark
+   ambulance
+   bathos
+   balderdash
+   canticle
+   consumerism

There are also two other forms of splice(): one that inserts a single element from another list and one that inserts a range from another list. See the Standard Library Reference resource on the website for details.

![](bbox=[0.15, 0.7, 0.87, 0.77])

# More Efficient Versions of Algorithms

In addition to splice(), the list class provides special implementations of several of the generic STL algorithms. The generic forms are covered in Chapter 13. Here we discuss only the specific versions provided by list.