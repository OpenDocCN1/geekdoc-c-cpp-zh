Line 9 creates a multimap in which the key type is int, the type of a key’s associated value is double and the elements are ordered in ascending order. Line 11 uses function count to determine the number of key–value pairs with a key of 15 (none yet, since the container is currently empty).

Line 15 uses function insert to add a new key–value pair to the multimap. The expression make_pair(15, 2.7) creates a pair object in which first is the key (15) of type int and second is the value (2.7) of type double. Function make_pair automatically uses the types that you specified for the keys and values in the multimap’s declaration (line 9). Line 16 inserts another pair object with the key 15 and the value 99.3. Then lines 18–19 output the number of pairs with key 15. As of C++11, you can use list initialization for pair objects, so line 15 can be simplified as

```
pairs.insert({ 15, 2.7 });
```

Similarly, C++11 enables you to use list initialization to initialize an object being returned from a function. For example, if a function returns a pair containing an int and a double, you could write:

```
return { 15, 2.7 };
```

Lines 22–26 insert five additional pairs into the multimap. The range-based for statement in lines 31–32 outputs the contents of the multimap, including both keys and values. We infer the type of the loop’s control variable (a pair containing an int key and a double value) with keyword auto. Line 32 accesses the members of the current pair in each element of the multimap. Notice in the output that the keys appear in ascending order.

# C++11: List Initializing a Key–Value Pair Container

In this example, we used separate calls to member function insert to place key–value pairs in a multimap. If you know the key–value pairs in advance, you can use list initialization when you create the multimap. For example, the following statement initializes a multimap with three key–value pairs that are represented by the sublists in the main initializer list:

```
multimap< int, double, less< int > > pairs = {{ 10, 22.22 }, { 20, 9.345 }, { 5, 77.54 }};
```

# 15.6.4 map Associative Container

The map associative container (from header <map>) performs fast storage and retrieval of unique keys and associated values. Duplicate keys are not allowed—a single value can be associated with each key. This is called a one-to-one mapping. For example, a company that uses unique employee numbers, such as 100, 200 and 300, might have a map that associates employee numbers with their telephone extensions—4321, 4115 and 5217, respectively. With a map you specify the key and get back the associated data quickly. Providing the key in a map’s subscript operator [] locates the value associated with that key in the map. Insertions and deletions can be made anywhere in a map. If the order of the keys is not important, you can use unordered_map (header <unordered_map>) instead.

Figure 15.18 demonstrates a map and uses the same features as Fig. 15.17 to demonstrate the subscript operator. Lines 27–28 use the subscript operator of class map. When the subscript is a key that’s already in the map (line 27), the operator returns a reference to the associated value. When the subscript is a key that’s not in the map (line 18), the operator