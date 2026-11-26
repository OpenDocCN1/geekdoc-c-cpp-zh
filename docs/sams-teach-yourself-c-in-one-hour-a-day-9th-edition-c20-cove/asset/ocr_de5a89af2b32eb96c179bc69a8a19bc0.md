```
4: template <typename T>
5: void DisplayContents(const T& container)
6: {
7:   for(auto element = container.cbegin();
8:        element != container.cend();
9:        ++ element )
10:     cout << *element << ' ';
11:
12:   cout << endl;
13: }
14:
15: int main()
16: {
17:   list<int> linkInts1;
18:
19:   // Inserting elements at the beginning...
20:   linkInts1.insert(linkInts1.begin(), 2);
21:   linkInts1.insert(linkInts1.begin(), 1);
22:
23:   // Inserting an element at the end...
24:   linkInts1.insert(linkInts1.end(), 3);
25:
26:   cout << "The contents of list 1 after inserting elements:" << endl;
27:   DisplayContents(linkInts1);
28:
29:   list<int> linkInts2;
30:
31:   // Inserting 4 elements of the same value 0...
32:   linkInts2.insert(linkInts2.begin(), 4, 0);
33:
34:   cout << "The contents of list 2 after inserting ";
35:   cout << linkInts2.size() << " elements of a value:" << endl;
36:   DisplayContents(linkInts2);
37:
38:   list<int> linkInts3;
39:
40:   // Inserting elements from another list at the beginning...
41:   linkInts3.insert(linkInts3.begin(),
42:                    linkInts1.begin(), linkInts1.end());
43:
44:   cout << "The contents of list 3 after inserting the contents of ";
45:   cout << "list 1 at the beginning:" << endl;
46:   DisplayContents(linkInts3);
47:
48:   // Inserting elements from another list at the end...
```