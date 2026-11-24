```
#region IEnumerable<KeyValuePair<TKey, TValue>> Members

// Define a GetEnumerator method that returns an
// IEnumerator<KeyValuePair<TKey, TValue>> object.
public IEnumerator<KeyValuePair<TKey, TValue>> GetEnumerator()
{
    // Enumerators are discussed in the next lesson.
    throw new NotImplementedException();
}

#endregion

#region IEnumerable Members

// Add a IEnumerable.GetEnumerator method to implement the
// nongeneric IEnumerable interface.
IEnumerator IEnumerable.GetEnumerator()
{
    // This should always return the result of calling the generic
    // GetEnumerator method.
    return GetEnumerator();
}

#endregion
}
```

Question: You develop a dictionary collection class and implement the *IDictionary<TKey, TValue>* interface. You must use the underlying *Dictionary<TKey, TValue>* class as an internal data store. When you implement the *CopyTo* method that the interface requires, you discover that the generic dictionary class does not expose a public *CopyTo* method. The generic dictionary class implements the *CopyTo* method that the interface defines explicitly. Implementing the interface explicitly avoids exposing the *CopyTo* method when referencing a collection by using the *Dictionary<TKey, TValue>* type. When might you use this approach in collections that you develop?