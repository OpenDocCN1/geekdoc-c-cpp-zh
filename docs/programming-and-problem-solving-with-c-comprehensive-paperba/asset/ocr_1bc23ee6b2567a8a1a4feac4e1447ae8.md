| Name | Number |
|---|---|
| ["Helmand"] | 5550101 |
| ["Jeng"] | 5552345 |
| ["Kellaug"] | 8881077 |
| ["Lepoutre"] | 9994280 |
| ["Marin"] | 7714444 |
| ["McCartney"] | 5550003 |
| ["Meely"] | 8884902 |
| ["Melchiore"] | 5557391 |
| ["Smitte"] | 8883129 |
| ["Teernsma"] | 7713618 |

FIGURE 17.14 A Conceptual Illustration of a map

The following statements

```
```cpp
map<string, int>::iterator place;
place = phonebook.find("Eben Johnson");
cout << *place.first << ": " << *place.second << endl;
phonebook.erase(place);
```
```

cause find to return an iterator pointing to this pair element of phonebook. After dereferencing the iterator, we can use first and second to output the two parts of the pair. The last statement erases the element.

This is all well and good, but a bit tedious to code. Wouldn't it be nice if we could just use array syntax? That's the other big difference between the set and the map. With map, the [] operator is overloaded, enabling us to write the preceding code segment as follows:

```
```cpp
map<string, int> phonebook;
string name = "Eben Johnson";
phonebook[name] = 5550001;
cout << name << ": " << phonebook[name] << endl;
phonebook.erase(name);
```
```

As we see, in the following case study, a map can also be used to convert input strings to enum values.

+   - 17.6.1 What is an associative data structure? (p. 930)
+   - 17.6.2 What is the main difference between a set and a map? (p. 933)
+   - 17.6.3 Which operator is overloaded in a map container that makes it easy to store and retrieve values from it? (p. 934)
+   - 17.6.4 Why do we call a map an associative structure? (p. 933)
+   - 17.6.5 How would you insert the number 42 into a map called matches, at a location with the key value "answer"? (pp. 933–934)