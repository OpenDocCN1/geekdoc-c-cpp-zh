```
14;
15: int main()
16: {
17:     forward_list<int> flistIntegers{ 3, 4, 2, 2, 0 };
18:     flistIntegers.push_front(1);
19:
20:     cout << "Contents of forward_list: " << endl;
21:     DisplayContents(flistIntegers);
22:
23:     flistIntegers.remove(2);
24:     flistIntegers.sort();
25:     cout << "Contents after removing 2 and sorting: " << endl;
26:     DisplayContents(flistIntegers);
27:
28:     return 0;
29: }
```

# ## Output

Contents of forward_list:
1 3 4 2 0
Contents after removing 2 and sorting:
0 1 3 4

# ## Analysis

As the example shows, forward_list is similar in function to list. As forward_list doesn't support bidirectional iteration, you can use operator++, but not operator--, on an iterator. This example demonstrates the use of the function remove() in Line 23 to remove all elements with the value 2. Line 29 demonstrates sort() with the default sort predicate that uses std::less<>().

The advantage of forward_list is that, because it is a singly linked list, its memory consumption is slightly lower than that of list (as an element needs to know only the next element but not the previous one).