> NOTE If you want to compare all elements of two containers of the same type, you can just use operators such as operator== or operator< instead of one of these algorithms. The algorithms are useful for comparing subranges, C-style arrays, sequences of elements from different container types, and so on.

Here are some examples of these algorithms in action:

```
vector<int> myVector;
list<int> myList;

printLn("Populate the vector.*");
populateContainer(myVector);
printLn("Populate the list.*");
populateContainer(myList);

// Compare the two containers
if (equal(cbegin(myVector), cend(myVector),
    cbegin(myList), cend(myList))) {
  printLn("The two containers have equal elements*");
} else {
  // If the containers were not equal, find out why not
  auto miss { mismatch(cbegin(myVector), cend(myVector),
                       cbegin(myList), cend(myList)) };
  printLn("The following initial elements are the same in *"
          "the vector and the list:*");
  for (auto iter { cbegin(myVector) }; iter != miss.first; ++iter) {
    print(*iter, " ");
  }
  printLn("");
}

// Now order them.
if (lexicographical_compare(cbegin(myVector), cend(myVector),
                            cbegin(myList), cend(myList))) {
  printLn("The vector is lexicographically first.*");
} else {
  printLn("The list is lexicographically first.*");
}
```

Here is a sample run of the program:

```
Populate the vector:
Enter a number (0 to stop): 5
Enter a number (0 to stop): 6
Enter a number (0 to stop): 7
Enter a number (0 to stop): 0
Populate the list:
Enter a number (0 to stop): 5
Enter a number (0 to stop): 6
Enter a number (0 to stop): 9
Enter a number (0 to stop): 8
```