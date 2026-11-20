
- Algorithm addAll appends all the elements in an array to a collection (p. 851), frequency (p. 851) calculates how many elements in the collection are equal to the specified element, and disjoint (p. 851) determines whether two collections have elements in common.
- Algorithms min and max find the smallest and largest items in a collection.
- The Comparator interface (p. 842) provides a means of sorting a Collection's elements in an order other than their natural order.
- Collections method reverseOrder (p. 843) returns a Comparator object that can be used with sort to sort a collection's elements in reverse order.
- Algorithm shuffle (p. 845) randomly orders the elements of a list.
- Algorithm binarySearch (p. 849) locates an object in a sorted list.

## Section 20.8 Stack Class of Package java.util

Class Stack (p. 853) extends Vector. Stack method push (p. 854) adds its argument to the top of the stack. Method pop (p. 855) removes the top element of the stack. Method peek returns a reference to the top element without removing it. Stack method isEmpty (p. 855) determines whether the stack is empty.

## Section 20.9 PriorityQueue and Interface Queue

- Interface Queue (p. 832) extends interface Collection and provides additional operations for inserting, removing and inspecting elements in a queue.
- PriorityQueue (p. 855) implements interface Queue and orders elements by their natural ordering or by a Comparator object that is supplied to the constructor.
- PriorityQueue method offer (p. 855) inserts an element at the appropriate location based on priority order. Method poll (p. 855) removes the highest-priority element of the priority queue. Method peek gets a reference to the highest-priority element of the priority queue. Method clear (p. 855) removes all elements in the priority queue. Method size (p. 855) gets the number of elements in the priority queue.

## Section 20.10 Sets

- A Set (p. 832) is an unordered Collection that contains no duplicate elements. HashSet (p. 856) stores its elements in a hash table. TreeSet (p. 856) stores its elements in a tree.
- Interface SortedSet (p. 857) extends Set and represents a set that maintains its elements in sorted order. Class TreeSet implements SortedSet.
- TreeSet method headSet (p. 858) gets a TreeSet view containing elements that are less than a specified element. Method tailSet (p. 859) gets a TreeSet view containing elements that are greater than or equal to a specified element. Any changes made to these views are made to the original TreeSet.

## Section 20.11 Maps

- Maps (p. 859) store key-value pairs and cannot contain duplicate keys. HashMap (p. 859) and Hashtable (p. 859) store elements in a hash table, and TreeMap (p. 859) store elements in a tree.
- HashMap takes two type arguments—the type of key and the type of value.
- HashMap method put (p. 862) adds a key-value pair to a HashMap. Method get (p. 862) locates the value associated with the specified key. Method isEmpty (p. 863) determines if the map is empty.
- HashMap method keySet (p. 862) returns a set of the keys. Map method size (p. 863) returns the number of key/value pairs in the Map.
- Interface SortedMap (p. 859) extends Map and represents a map that maintains its keys in sorted order. Class TreeMap implements SortedMap.

## Section 20.12 Properties Class

- A Properties object (p. 863) is a persistent subclass of Hashtable.
- The Properties no-argument constructor creates an empty Properties table. An overloaded constructor receives a Properties object containing default property values.
- Properties method setProperty (p. 863) specifies the value associated with its key argument. Method getProperty (p. 863) locates the value of the key specified as an argument. Method store (p. 865) saves the contents of a Properties object to specified OutputStream. Method load (p. 865) restores the contents of a Properties object from the specified InputStream.

## Section 20.13 Synchronized Collections

- Collections from the collections framework are unsynchronized. Synchronization wrappers (p. 866) are provided for collections that can be accessed by multiple threads simultaneously.

## Section 20.14 Unmodifiable Collections

- Unmodifiable collection wrappers (p. 866) throw UnsupportedOperationExceptions (p. 839) if attempts are made to modify the collection.

## Section 20.15 Abstract Implementations

The collections framework provides various abstract implementations of collection interfaces from which you can quickly flesh out complete customized implementations.

## Self-Review Exercises

### 20.1 Fill in the blanks in each of the following statements:

- a) A(n) ______ is used to iterate through a collection and can remove elements from the collection during the iteration.
- b) An element in a List can be accessed by using the element’s ______.
- c) Assuming that myArray contains references to double objects, ______ occurs when the statement "myArray[ 0 ] = 1.25;" executes.
- d) Java classes ______ and ______ provide the capabilities of arraylike data structures that can resize themselves dynamically.
- e) If you do not specify a capacity increment, the system will ______ the size of the Vector each time additional capacity is needed.
- f) You can use a(n) ______ to create a collection that offers only read-only access to others while allowing read/write access to yourself.
- g) Assuming that myArray contains references to double objects, ______ occurs when the statement "double number = myArray[ 0 ];"; executes.
- h) Collections algorithm ______ determines if two collections have elements in common.

### 20.2 Determine whether each statement is true or false. If false, explain why.

- a) Values of primitive types may be stored directly in a collection.
- b) A Set can contain duplicate values.
- c) A Map can contain duplicate keys.
- d) A LinkedList can contain duplicate values.
- e) Collections is an interface.
- f) Iterators can remove elements.
- g) With hashing, as the load factor increases, the chance of collisions decreases.
- h) A PriorityQueue permits null elements.

## Answers to Self-Review Exercises

20.1 a) Iterator. b) index. c) autoboxing. d) ArrayList, Vector. e) double. f) unmodifiable wrapper. g) auto-unboxing. h) disjoint.

- 20.2
  - a) False. Autoboxing occurs when adding a primitive type to a collection, which means the primitive type is converted to its corresponding type-wrapper class.
  - b) False. A Set cannot contain duplicate values.
  - c) False. A Map cannot contain duplicate keys.
  - d) True.
  - e) False. Collections is a class; Collection is an interface.
  - f) True.
  - g) False. As the load factor increases, fewer slots are available relative to the total number of slots, so the chance of a collision increases.
  - h) False. Attempting to insert a null element causes a NullPointerException.

## Exercises

### 20.3
Define each of the following terms:
- a) Collection
- b) Collections
- c) Comparator
- d) List
- e) load factor
- f) collision
- g) space/time trade-off in hashing
- h) HashMap

### 20.4
Explain briefly the operation of each of the following methods of class Vector:
- a) add
- b) set
- c) remove
- d) removeAllElements
- e) removeElementAt
- f) firstElement
- g) lastElement
- h) contains
- i) indexOf
- j) size
- k) capacity

### 20.5
Explain why inserting additional elements into a Vector object whose current size is less than its capacity is a relatively fast operation and why inserting additional elements into a Vector object whose current size is at capacity is a relatively slow operation.

### 20.6
By extending class Vector, Java's designers were able to create class Stack quickly. What are the negative aspects of this use of inheritance, particularly for class Stack?

### 20.7
Briefly answer the following questions:
- a) What is the primary difference between a Set and a Map?
- b) What happens when you add a primitive type (e.g., double) value to a collection?
- c) Can you print all the elements in a collection without using an Iterator? If yes, how?

### 20.8
Explain briefly the operation of each of the following Iterator-related methods:
- a) iterator
- b) hasNext
- c) next

### 20.9
Explain briefly the operation of each of the following methods of class HashMap:
- a) put
