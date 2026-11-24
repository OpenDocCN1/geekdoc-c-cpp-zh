```
return items.Remove(key);
}
// Define a TryGetValue method that returns a bool value to
// indicate whether the method was successful, and if it was, sets
// the value of the output parameter to the value that corresponds
// to the specified key.
public bool TryGetValue(TKey key, out TValue value)
{
    return items.TryGetValue(key, out value);
}

// Define a Values property that returns an ICollection object
// of the values that are stored in the collection.
public ICollection<TValue> Values
{
    get { return items.Values; }
}

// Define an indexer that reads/writes the value for an item in
// the collection, based on the key specified.
public TValue this[TKey key]
{
    get
    {
        return items[key];
    }
    set
    {
        items[key] = value;
    }
}

#endregion

#region ICollection<KeyValuePair<TKey,TValue>> Members

// Define an overload of the Add method to implement the
// ICollection<T> interface. Use the KeyValuePair<TKey, TValue>
// generic type as the type parameter.
public void Add(KeyValuePair<TKey, TValue> item)
{
    // Call the Add method that was already defined by using the
    // properties of the item parameter as the parameters for the
    // Add method.
    Add(item.Key, item.Value);
}

// Define a Clear method that removes all of the items from the
// collection.
```