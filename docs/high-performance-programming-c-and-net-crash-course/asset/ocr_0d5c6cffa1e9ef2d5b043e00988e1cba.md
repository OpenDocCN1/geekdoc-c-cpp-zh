```
// Accessing elements by index (constant time)
```

```
int fourthElement = numbersList[3]; // Retrieves the fourth element (index 3)
```

```
...
```

Lists are suitable for scenarios where dynamic resizing is required, and elements need to be added or removed frequently. They provide efficient element access by index and offer various operations like adding, removing, and searching elements with good performance characteristics. However, inserting or removing elements at the beginning or middle of the list can be less efficient compared to adding/removing at the end.

**3. Dictionaries:** Dictionaries are key-value pair data structures that provide efficient lookups based on keys. They use hashing techniques internally, allowing constant-time access to elements by their keys. Dictionaries are ideal for scenarios where quick lookup operations are required based on unique identifiers.

```
... csharp
```

```
// Example 3: Using Dictionaries for Key-Value Pair Lookups
```

```
Dictionary<string, int> ageDictionary = new Dictionary<string, int>()
```

```
{
```

```
{ "Alice", 30 },
```