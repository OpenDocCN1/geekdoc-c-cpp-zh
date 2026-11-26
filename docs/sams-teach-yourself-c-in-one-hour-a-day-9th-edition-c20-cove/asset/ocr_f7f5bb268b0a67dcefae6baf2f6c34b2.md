```
6:  string strOriginal("Use views instead of copies of strings");
7:  string_view fullView(strOriginal); // a full view
8:
9:  cout << "The full view shows: " << fullView << endl;
10:
11:  cout << "The first instance of 'v' is at position: "
12:       << fullView.find_first_of('v') << endl;
13:
14:  cout << "Is view starting with \"Use\": " <<
15:       (fullView.starts_with("Use") ? "true" : "false") << endl; // C+
16:
17:  cout << "Is view ending with \"strings\": " <<
18:       (fullView.ends_with("strings") ? "true" : "false") << endl; // C+
19:
20:  string_view partialView(strOriginal.c_str(), 9); // partial view
21:  cout << "Partial view shows: " << partialView << endl;
22:
23:  return 0;
24: }
```

# Output

The full view shows: Use views instead of copies of strings
The first instance of 'v' is at position: 4
Is view starting with "Use": true
Is view ending with "strings": true
Partial view shows: Use views

# Analysis

Usage of the `string_view` class instead of `string` is optional, and you should do it only if you wish to optimize performance. Listing 16.9 shows how you can view the string data without actually needing to duplicate it. Lines 12 and 15 demonstrate the use of the methods `starts_with()` and `ends_with()`, respectively, these methods were added to `string_view` in C++20. Lines 20 and 21 demonstrate how a partial view of the original string may be constructed.

# Tip

Use the `string_view` class instead of a duplicate in `std::string` in any case where you need to be viewing (that is, reading) a string but do not need to be modifying it.