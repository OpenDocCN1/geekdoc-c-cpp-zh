ICollection<T> interface, you must also implement the IEnumerable<T> interface. The ICollection<T> interface defines the following methods:

+   • Add. This method should add a new item to the collection. You must expose a public Add method if you need to use collection initializers with your type.

Note: To support collection initializers, your type must also implement the IEnumerable interface. The IEnumerable interface is covered in the next lesson.

+   • Clear. This method should remove all items from the collection.

+   • Contains. This method should return a value to indicate whether a particular item exists in the collection.

+   • CopyTo. This method copies the collection to a specified array.

+   • Remove. This method removes a single item from the collection.

In addition, the ICollection<T> interface also defines the following properties:

+   • Count. This property indicates how many items are in the collection.

+   • IsReadOnly. This property indicates whether the collection is read-only.

# The IList<T> Interface

The IList<T> interface is the base interface for linear collections that enable you to access elements by using an index. The IList<T> interface inherits from the ICollection<T> interface. The IList<T> interface defines the following methods:

+   • IndexOf. This method returns a value that indicates the index in the collection of the first occurrence of a particular value.

+   • Insert. This method inserts a new item at the specified index in the collection.

+   • RemoveAt. This method removes a single item from the collection at the specified index.

In addition, the IList<T> interface also defines the Item property. This property is an indexer that enables you to get or set the value at a specified index in the collection.