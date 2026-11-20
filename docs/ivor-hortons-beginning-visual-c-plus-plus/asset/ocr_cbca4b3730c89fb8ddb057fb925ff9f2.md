```
string number = phonebook[Person("Jack*", "J*ones")];
```

This stores the object corresponding to the key

```
Person("Jack*", "J*ones")
```

in number. If the key is not in the map, then a pair entry will be inserted into the map for this key, with the object as the default for the object type; here, the no-arg Person class constructor will be called to create the object for this key if the entry is not there.

Of course, you may not want a default object inserted when you attempt to retrieve an object corresponding to a given key. In this case, you could use the find() function to check whether there's an entry for a given key, and then retrieve it:

```
string number;
Person key = Person("Jack", "J*ones");
auto iter = phonebook.find(key);
if (iter != phonebook.end())
{
    number = iter->second;
    cout << "The number is " << number << endl;
}
else
{
    cout << "No number for the key ";
    key.showPerson();
}
```

The find() function returns an iterator of type map<Person, string>::iterator that points to the object corresponding to the key if the key is present in the map, or to one past the last entry in the map, which corresponds to the iterator returned by the end() function. Thus, if iter is not equal to the iterator returned by end(), the entry is present, and you can access the object through the second member of the pair. If you want to prevent the object in the map from being modified, you could define the iterator type explicitly as map<Person, string>::const_iterator.

Calling the count() function for a map with a key as the argument will return a count of the number of entries found corresponding to the key. For a map, the value returned can only be 0 or 1, because each key in a map must be unique. A multimap container allows multiple entries for a given key, so in this case other values are possible for the return value from count().

# Other Map Operations

The erase() function enables you to remove a single entry, or a range of entries, from a map. You have two versions of erase() that will remove a single entry. One version requires an iterator as the argument pointing to the entry to be erased, and the other requires a key corresponding to the entry to be erased. For example:

```
Person key = Person("Jack", "J*ones");
auto count = phonebook.erase(key);
if (count == 0)
    cout << "Entry was not found." << endl;
```