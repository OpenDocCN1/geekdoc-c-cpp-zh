> **Software Engineering Observation 16.5** You can use an unmodifiable wrapper to create a collection that offers read-only access to others, while allowing read-write access to yourself. You do this simply by giving others a reference to the unmodifiable wrapper while retaining for yourself a reference to the original collection.

# public static method headers

```
<T> Collection<T> unmodifiableCollection(Collection<T> c)
<T> List<T> unmodifiableList(List<T> list)
<T> Set<T> unmodifiableSet(Set<T> s)
<T> SortedSet<T> unmodifiableSortedSet(SortedSet<T> s)
<K, V> Map<K, V> unmodifiableMap(Map<K, V> m)
<K, V> SortedMap<K, V> unmodifiableSortedMap(SortedMap<K, V> m)
```

Fig. 16.19 | Some unmodifiable wrapper methods.

# 16.13 Abstract Implementations

The collections framework provides various abstract implementations of Collection interfaces from which you can quickly “flesh out” complete customized implementations. These abstract implementations include a thin Collection implementation called an AbstractCollection, a List implementation that allows array-like access to its elements called an AbstractList, a Map implementation called an AbstractMap, a List implementation that allows sequential access (from beginning to end) to its elements called an AbstractSequentialList, a Set implementation called an AbstractSet and a Queue implementation called AbstractQueue. You can learn more about these classes at http://docs.oracle.com/javase/8/docs/api/java/util/package-summary.html. To write a custom implementation, you can extend the abstract implementation that best meets your needs, implement each of the class’s abstract methods and override the class’s concrete methods as necessary.

# 16.14 Java SE 9: Convenience Factory Methods for Immutable Collections

Java SE 9 adds new static convenience factory methods to interfaces List, Set and Map that enable you to create small immutable collections—they cannot be modified once they are created (JEP 269). We introduced factory methods in Section 10.12—the word factory indicates that these methods create objects. They’re convenient because you simply pass the elements as arguments to a convenience factory method, which creates the collection and adds the elements to the collection for you.