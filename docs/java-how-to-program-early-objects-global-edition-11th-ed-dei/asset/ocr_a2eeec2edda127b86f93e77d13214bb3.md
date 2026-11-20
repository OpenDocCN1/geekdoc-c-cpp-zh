```
Enter a string;
this is a sample sentence with several words this is another sample
sentence with several different words
Map contains:
Key                 Value
a                   1
another             1
different           1
is                  2
sample              2
sentence            2
several             2
this                2
with                2
words               2
size: 10
isEmpty: false
```

Fig. 16.17 | Program counts the number of occurrences of each word in a String. (Part 3 of 3).

Line 14 calls method createMap (lines 19–40), which uses a Map to store the number of occurrences of each word in the sentence. Line 22 obtains the user input, and line 25 tokenizes it. For each token, lines 28–39 convert the token to lowercase letters (line 29), then call map method containsKey (line 32) to determine whether the word is in the map (and thus has occurred previously in the string). If the Map does not contain the word, line 37 uses Map method put to create a new entry, with the word as the key and an Integer object containing 1 as the value. Autoboxing occurs when the program passes integer 1 to method put, because the map stores the number of occurrences as an Integer. If the word does exist in the map, line 33 uses Map method get to obtain the key’s associated value (the count) in the map. Line 34 increments that value and uses put to replace the key’s associated value. Method put returns the key’s prior associated value, or null if the key was not in the map.

> **Error-Prevention Tip 16.1**
> Always use immutable keys with a Map. The key determines where the corresponding value is placed. If the key has changed since the insert operation, when you subsequently attempt to retrieve that value, it might not be found. In this chapter’s examples, we use Strings as keys and Strings are immutable.

Method displayMap (lines 43–58) displays all the entries in the map. It uses HashMap method keySet (line 44) to get a set of the keys. The keys have type String in the map, so method keySet returns a generic type Set with type parameter specified to be String. Line 47 creates a TreeSet of the keys, in which the keys are sorted. Lines 52–54 access each key and its value in the map. Line 53 displays each key and its value using format specifier %-10s to left align each key and format specifier %10s to right align each value. The keys are displayed in ascending order. Line 57 calls Map method size to get the number of key-value pairs in the map, and calls Map method isEmpty, which returns a boolean indicating whether the Map is empty.