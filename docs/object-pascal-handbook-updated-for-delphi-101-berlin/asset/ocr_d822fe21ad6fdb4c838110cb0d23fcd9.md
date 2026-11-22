```
end;
```

The method above gets the object mapped to the given key, and uses its data. Behind the scenes, the first time a specific object is used, the property access method triggers the loading of the entire data for the TCustomer object.

# Dictionaries vs. String Lists

Over the years many Object Pascal developers, myself included, have overused the TStringList class. Not only you can use it for a plain list of strings and for a list of name/value pairs, but you can also use it to have a list objects associated with strings and search these objects. Since the introduction of generics, it is much better to use them instead of this use a favorite tool as a swiss-army knife kind of approach.

Specific and focused container classes are a much better option. For example, a generic TDictionary with a string key and an object-value will generally be better than a string list on two counts: cleaner and safer code, as there will be fewer type casts involved, and faster execution, given that dictionaries use hash tables.

To demonstrate these differences I've written a rather simple application project, called StringListVsDictionary. Its main form stores two identical lists, declared as:

```
private
  slist: TStringList;
  sdict: TDictionary<string,TMyObject>;
```

The lists are filled with random but identical entries by a cycle, which repeats this code:

```
slist.AddObject (aName, anobject);
sdict.Add (aName, anobject);
```

Two buttons retrieve each element of the list and does a search by name on each of them. Both methods scan the string list for the values, but the first locates the objects in the string list, while the second uses the dictionary. Notice that in the first case you need an as cast to get back the given type, while the dictionary is tied to that class already. Here is the main loop of the two methods:

```
thetotal := 0;
for i := 0 to slist.Count -1 do
begin
  aname := slist[i];
  // now search for it
  anindex := slist.Indexof (aname);
  // get the object
  anobject := slist.objects [anIndex] as TMyObject;
```