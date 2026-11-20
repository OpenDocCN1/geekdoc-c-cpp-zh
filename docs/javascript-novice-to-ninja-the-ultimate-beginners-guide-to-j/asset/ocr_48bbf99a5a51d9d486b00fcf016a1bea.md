At first glance, maps appear to be similar to JavaScript objects (covered in Chapter 5), but they have some noticeable differences:

+   - Objects are limited to using strings for key values, whereas maps can use any data type as a key.
+   - There is no efficient way to find the number of key-value pairs an object has, whereas this is easy to do with maps using the size property.
+   - Objects have methods that can be called (see Chapter 5) and prototypes that can be used to create a chain of inheritance (see Chapter 12), whereas maps are solely focused on the storage and retrieval of key-value pairs.
+   - The value of an object's properties can be accessed directly, whereas maps restrict you to using the get() method to retrieve any values.

# ## Creating Maps

An empty map object can be created using the new operator and Map() constructor:

```
```javascript
const romanNumerals = new Map();
```
```

There is, at the time of writing, no literal notation for creating maps.

# ## Adding Entries To Maps

The set() method can be used to add a key and value pair to a map. The first value is the key and the second is the value:

```
```javascript
romanNumerals.set(1, 'I');
<< Map { 1 => 'I' }
```
```

The return value shows the mapping with the key connected to the value using the “hash rocket” symbol (=>).

Multiple items can be added to the set by repeatedly calling the set() method in one go: