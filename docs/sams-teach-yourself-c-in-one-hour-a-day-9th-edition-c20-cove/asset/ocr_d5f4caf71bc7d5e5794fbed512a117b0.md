```
if(elementFound)
 cout << "Element found in the vector!" << endl;
```

Listing 23.10 demonstrates the STL algorithms std::sort(), which can sort a range; std::binary_search(), which can search a sorted range; and std::unique(), which eliminates duplicate neighboring elements (that become neighbors after a sort() operation).

# Input

# Listing 23.10 Using sort(), binary_search(), and unique()

```
0: #include <algorithm>
1: #include <vector>
2: #include <string>
3: #include <iostream>
4: using namespace std;
5:
6: template <typename T>
7: void DisplayContents(const T& container)
8: {
9:    for_each(container.begin(), container.end(),
10:             [](const auto& element) { cout << element << ' '; });
11: }
12:
13: int main()
14: {
15:   vector<string> names{"John", "jack", "sean", "Anna"};
16:
17:   // insert a duplicate
18:   names.push_back("jack");
19:
20:   cout << "The initial contents of the vector are:\n";
21:   DisplayContents(names);
22:
23:   cout << "\nThe sorted vector contains names in the order:\n";
24:   sort(names.begin(), names.end());
25:   DisplayContents(names);
26:
27:   cout << "\nSearching for \"John\" using 'binary_search':\n";
28:   bool found = binary_search(names.begin(), names.end(), "John");
29:
30:   if(found)
31:     cout << "Result: \"John\" was found in the vector!\n";
32:   else
```