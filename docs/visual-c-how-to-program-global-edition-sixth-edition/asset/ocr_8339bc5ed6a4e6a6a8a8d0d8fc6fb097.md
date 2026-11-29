online section of Chapter 16) in line 28 to divide the string by its whitespace characters. In the regular expression \\s+, \\s means whitespace and + means one or more of the expression to its left—so the words are separated by one or more whitespace characters, which are discarded. This creates an array of “words,” which we then store in local variable words.

# SortedDictionary Methods ContainsKey and Add

Lines 31–45 iterate through the array variables. Each word is converted to lowercase with string method ToLower, then stored in variable word (line 33). Next, line 36 calls SortedDictionary method ContainsKey to determine whether the word is in the dictionary. If that word occurred previously in the sentence. If the SortedDictionary does not contain an entry for the word, line 43 uses SortedDictionary method Add to create a new entry in the dictionary, with the lowercase word as the key and 1 as the value.

Common Programming Error 21.2
Using the Add method to add a key that already exists in the hash table causes an ArgumentException.

# SortedDictionary Indexer

If the word is already a key in the hash table, line 38 uses the SortedDictionary’s indexer to obtain and set the key’s associated value (the word count) in the dictionary. Using the set accessor with a key that does not exist in the hash table creates a new entry, as if you had used the Add method, so line 43 could have been written as

```
dictionary[ key ] = 1;
```

Common Programming Error 21.3
Invoking the get accessor of a SortedDictionary indexer with a key that does not exist in the collection causes a KeyNotFoundException.

# Method DisplayDictionary

Line 47 returns the dictionary to the Main method, which then passes it to method DisplayDictionary (lines 51–65), which displays all the key–value pairs. This method uses read-only property Keys (line 59) to get an ICollection<T> that contains all the keys. Because the interface ICollection<T> extends IEnumerable<T>, we can use this collection in the foreach statement in lines 59–62 to iterate over the keys. This loop accesses and outputs each key and its corresponding value using the iteration variable and the SortedDictionary indexer’s get accessor. Each key and value is displayed left aligned in a field width of 12 positions. Because a SortedDictionary stores its key–value pairs in a binary search tree, the key–value pairs are displayed with the keys in sorted order. Line 64 uses SortedDictionary property Count to get the number of key–value pairs in the dictionary.

# Iterating Over a SortedDictionary's KeyValuePairs

Lines 59–62 could have also used the foreach statement with the SortedDictionary object itself, instead of using the Keys property. If you use a foreach statement with a SortedDictionary object, the iteration variable will be of type KeyValuePair<K, V>. The enumerator of a SortedDictionary uses the KeyValuePair<K, V> struct value type to store key–value pairs. KeyValuePair<K, V> provides properties Key and Value for retrieving the key and value of the current element.