```
33:  cout << "Element not found " << endl;
34:
35:  // Erase adjacent duplicates
36:  auto newEnd = unique(names.begin(), names.end());
37:  names.erase(newEnd, names.end());
38:
39:  cout << "The contents of the vector after using 'unique':\n";
40:  DisplayContents(names);
41:
42:  return 0;
43: }
```

# Output

The initial contents of the vector are:
John jack sean Anna jack
The sorted vector contains names in the order:
Anna John jack jack sean
Searching for "John" using the 'binary_search':
Result: "John" was found in the vector!
The contents of the vector after using 'unique':
Anna John jack sean

# Analysis

The listing first sorts the sample vector names in Line 24, before using binary_search() in Line 28 to find "John" in it. Similarly, std::unique() is used in Line 36 to delete the second occurrence of an adjacent duplicate. Note that unique(), like remove(), does not resize the container. It results in values being shifted but not a reduction in the total number of elements. To ensure that you don't have unwanted or unknown values at the tail end of the container, always follow a call to unique() with vector::erase(), using the iterator returned by unique(), as demonstrated in Line 37.

# Caution

> Algorithms such as binary_search() are effective only in sorted containers. Use of this algorithm on an unsorted vector can have undesirable consequences.

# Note

> The usage of stable_sort() is the same as the usage of sort(), which you saw earlier. stable_sort() ensures that the relative order of the sorted elements is maintained. Maintaining relative order comes at the cost of performance—a factor that needs to be kept in mind, especially if the