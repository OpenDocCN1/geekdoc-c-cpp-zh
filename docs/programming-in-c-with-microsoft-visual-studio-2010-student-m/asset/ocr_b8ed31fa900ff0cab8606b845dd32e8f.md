# What Is an Enumerator?

![](bbox=[0.203, 0.153, 0.865, 0.513])

# Key Points

An enumerator is a type that provides a method that returns each item in a collection in an order that is appropriate to the collection. With some collections, the order is not important. For example, with a list class, the sequence in which items are added to the list governs the order. In other collection classes, the order is more significant. For example, in the SortedList class, the items are returned in ascending order according to the key that was specified when the items were added to the collection.

You can think of an enumerator as a pointer to items in a collection. When you instantiate an enumerator, you can initialize it to refer to the first item in the collection. You can retrieve the value that is found in the collection through this reference, and then you can move the pointer to reference the next item, in sequence.

When you use a foreach statement in your application, the foreach statement uses an enumerator that your class generates to retrieve each of the items from the collection. You can implement the enumerator to return items from your collection class in the order that is most appropriate to your collection class.