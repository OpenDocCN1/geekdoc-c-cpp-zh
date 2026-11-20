
Java 1.5 introduced a major new language feature called *generics* that is aimed specifically at making collections easier to work with. Specifically, the generics feature lets you create list objects, such as `ArrayList` or `LinkedList`, that are bound to a specific data type, such as strings or integers.

Because generics are an integral part of how collections work in Java 1.5 and subsequent versions, I incorporate the generics feature into this chapter from the very start. I point out the differences for using `ArrayList` without generics along the way; just in case you’re using an older version of Java or are working with programs that were written before Java 1.5 became available. (For a complete explanation of how the generics feature works, you can move ahead to Book IV, Chapter 5.)

I have even more good news about new features: the major new feature of Java 8, *lambda expressions*, introduces an entirely new way of working with collections that is especially useful for efficiently dealing with collections that have a large number of items. For more information about working with these new collection features, see Chapter 6 of this minibook. And for more information about lambda expressions, see Book III, Chapter 7.

## Understanding the ArrayList Class

An array list is the most basic type of Java collection. You can think of an array list as being an array on steroids. It’s similar to an array but averts many of the most common problems of working with arrays, specifically the following:

- **An array list automatically resizes itself whenever necessary.** If you create an array with 100 elements, and then fill it up and need to add a 101st element, you’re out of luck. The best thing you can do is create a new array with 101 elements, copy the 100 elements from the old array to the new array to the new one, and then put the new data in the 101st element. With an array list, there’s never a limit to how many elements you can create. You can keep adding elements as long as you want.

- **An array list lets you insert elements into the middle of the collection.** With an array, inserting elements is pretty hard to do. Suppose that you have an array that can hold 100 elements, but only the first 50 have data. If you need to insert a new element after the 25th item, you first must make a copy of elements 26 through 50 to make room for the new element. With an array list, you just tell the array list you want to insert the new element after the 25th item; the array list takes care of shuffling things around.

- **An array list lets you delete items.** If you delete an item from an array, the deleted element becomes null, but the empty slot that was occupied by the item stays in the array. When you delete an item from an array list, any subsequent items in the array are automatically moved forward one position to fill the spot that was occupied by the deleted item.

The ArrayList class actually uses an array internally to store the data you add to the array list. The ArrayList class takes care of managing the size of this array. When you add an item to the array list, and the underlying array is full, the ArrayList class automatically creates a new array with a larger capacity and copies the existing items to the new array before it adds the new item.

The ArrayList class has several constructors and a ton of methods. For your reference, Table 3-1 lists the constructors and methods of the ArrayList class.

| Constructor | Explanation |
| --- | --- |
| ArrayList() | Creates an array list with an initial capacity of 10 elements. |
| ArrayList(int capacity) | Creates an array list with the specified initial capacity. |
| ArrayList(Collection c) | Creates an array list and copies all the elements from the specified collection into the new array list. |
| Method | Explanation |
| add(Object element) | Adds the specified object to the array list. If you specified a type when you created the array list, the object must be of the correct type. |
| add(int index, Object element) | Adds the specified object to the array list at the specified index position. If you specified a type when you created the array list, the object must be of the correct type. |
| addAll(Collection c) | Adds all the elements of the specified collection to this array list. |
| addAll(int index, Collection c) | Adds all the elements of the specified collection to this array list at the specified index position. |
| clear() | Deletes all elements from the array list. |
| clone() | Returns a shallow copy of the array list. The elements contained in the copy are the same object instances as the elements in the original. |
| contains(Object elem) | Returns a boolean that indicates whether the specified object is in the array list. |
| containsAll(Collection c) | Returns a boolean that indicates whether this array list contains all the objects that are in the specified collection. |
| ensureCapacity(int minCapacity) | Increases the array list's capacity to the specified value. (If the capacity is already greater than the specified value, this method does nothing.) |
| get(int index) | Returns the object at the specified position in the list. |
| indexOf(Object elem) | Returns the index position of the first occurrence of the specified object in the array list. If the object isn't in the list, it returns -1. |
| isEmpty() | Returns a boolean value that indicates whether the array list is empty. |
| iterator() | Returns an iterator for the array list. |
| lastIndexOf(Object elem) | Returns the index position of the last occurrence of the specified object in the array list. If the object isn't in the list, it returns -1. |
| remove(int index) | Removes the object at the specified index and returns the element that was removed. |
| remove(Object elem) | Removes an object from the list. Note that more than one element refers to the object; this method removes only one of them. It returns a boolean that indicates whether the object was in the list. |
| remove(int fromIndex, int toIndex) | Removes all objects whose index values are between the values specified. Note that the elements at the fromIndex and toIndex positions are not themselves removed. |
| removeAll(Collection c) | Removes all the objects in the specified collection from this array list. |
| retainAll(Collection c) | Removes all the objects that are not in the specified collection from this array list. |
| `set(int index, Object elem)` | Sets the specified element to the specified object. The element that was previously at that position is returned as the method's return value. |
| `size()` | Returns the number of elements in the list. |
| `toArray()` | Returns the elements of the array list as an array of objects (`Object[]`). |
| `toArray(type[] array)` | Returns the elements of the array list as an array whose type is the same as the array passed via the parameter. |

The rest of this chapter shows you how to use these constructors and methods to work with ArrayList objects.

## Creating an ArrayList Object

To create an array list, you first declare an ArrayList variable and then call the ArrayList constructor to instantiate an ArrayList object and assign it to the variable. You can do this on separate lines:

```
ArrayList signs;
signs = new ArrayList();
```

Alternatively, you can do it on a single line:

```
ArrayList signs = new ArrayList();
```

Here are a few things to note about creating array lists:

- The ArrayList class is in the java.util package, so your program must import either java.util.ArrayList or java.util.*.
- Unlike an array, an array list doesn't make you specify a capacity — though you can if you want. Here is a statement that creates an array list with an initial capacity of 100:
  `ArrayList signs = new ArrayList(100);`
  If you don't specify a capacity for the array list, the initial capacity is set to 10. Providing at least a rough estimate of how many elements each array list can hold when you create it is a good idea.
- The capacity of an array list is not a fixed limit. The ArrayList class automatically increases the list's capacity whenever necessary.
