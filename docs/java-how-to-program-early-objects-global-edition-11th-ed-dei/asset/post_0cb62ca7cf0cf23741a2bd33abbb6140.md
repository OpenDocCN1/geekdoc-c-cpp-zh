
The collections returned by the unmodifiable wrappers we discussed in Section 16.12 create immutable views of mutable collections—the reference to the original mutable collection can still be used to modify the collection. The convenience factory methods instead return custom collection objects that are truly immutable and optimized to store small collections. In Chapters 17 and 23, we explain how using lambdas and streams with immutable entities can help you create “parallelizable” code that will run more efficiently on today’s multi-core architectures. Figure 16.20 demonstrates these convenience factory methods for a List, a Set and two Maps.

> Common Programming Error 16.3 Calling any method that attempts to modify a collection returned by the List, Set or Map convenience factory methods results in an UnsupportedOperationException.

> Software Engineering Observation 16.6 In Java, collection elements are always references to objects. The objects referenced by an immutable collection may still be mutable.

```
// Fig. 16.20: FactoryMethods.java
// Java SE 9 collection factory methods.
import java.util.List;
import java.util.Map;
import java.util.Set;

public class FactoryMethods {
   public static void main(String[] args) {
      // create a List
      List<String> colorList = List.of("red", "orange", "yellow",
         "green", "blue", "indigo", "violet");
      System.out.printf("colorList: %s%n%n", colorList);

      // create a Set
      Set<String> colorSet = Set.of("red", "orange", "yellow",
         "green", "blue", "indigo", "violet");
      System.out.printf("colorSet: %s%n%n", colorSet);

      // create a Map using method "of"
      Map<String, Integer> dayMap = Map.of("Monday", 1, "Tuesday", 2,
         "Wednesday", 3, "Thursday", 4, "Friday", 5, "Saturday", 6,
         "Sunday", 7);
      System.out.printf("dayMap: %s%n%n", dayMap);

      // create a Map using method "ofEntries" for more than 10 pairs
      Map<String, Integer> daysPerMonthMap = Map.ofEntries(
         Map.entry("January", 31),
         Map.entry("February", 28),
         Map.entry("March", 31),
         Map.entry("April", 30),
         Map.entry("May", 31),
         Map.entry("June", 30),
         Map.entry("July", 31),
         Map.entry("August", 31),
         Map.entry("September", 30),
         Map.entry("October", 31),
         Map.entry("November", 30),
         Map.entry("December", 31)
      );
      System.out.printf("monthMap: %s%n", daysPerMonthMap);
   }
}
```

```
colorList: [red, orange, yellow, green, blue, indigo, violet]
colorSet: [yellow, green, red, blue, violet, indigo, orange]
dayMap: {Tuesday=2, Wednesday=3, Friday=5, Thursday=4, Saturday=6, Monday=1, Sunday=7}
monthMap: {April=30, February=28, September=30, July=31, October=31,
November=30, December=31, March=31, January=31, June=30, May=31, August=31}
```

```
colorList: [red, orange, yellow, green, blue, indigo, violet]
colorSet: [violet, yellow, orange, green, blue, red, indigo]
dayMap: {Saturday=6, Tuesday=2, Wednesday=3, Sunday=7, Monday=1, Thursday=4, Friday=5}
monthMap: {February=28, August=31, July=31, November=30, April=30, May=31,
December=31, September=30, January=31, March=31, June=30, October=31}
```

Fig. 16.20 | Java SE 9 collection factory methods. (Part 2 of 2.)

## List Interface's Convenience Factory Method of

Lines 10–11 use the List convenience factory method of to create an immutable List<String>. Method has overloads for Lists of zero to 10 elements and an additional overload that can receive any number of elements. Line 12 displays the String representation of the List’s contents—recall that this automatically iterates through the List’s elements to create the String. Also, the returned List’s elements are guaranteed to be in the same order as method’s arguments.

> **Performance Tip 16.2** The collections returned by the convenience factory methods are optimized for up to 10 elements (for Lists and Sets) or key-value pairs (for Maps).

> **Software Engineering Observation 16.7** Method is overloaded for zero to 10 elements because research showed that these handle the vast majority of cases in which immutable collections are needed.

**Performance Tip 16.3** Method of’s overloads for zero to 10 elements eliminate the extra overhead of processing variable-length argument lists. This improves the performance of applications that create small immutable collections.

**Common Programming Error 16.4** The collections returned by the convenience factory methods are not allowed to contain null values—these methods throw a NullPointerException if any argument is null.

## Set Interface's Convenience Factory Method of

Lines 15–16 use the Set convenience factory method of to create an immutable Set<String>. As with List’s method of, Set’s method of has overloads for Sets of zero to 10 elements and an additional overload that can receive any number of elements. Line 17 displays the String representation of the Set’s contents. Note that we showed two sample outputs of this program and that the order of the Set’s elements is different in each output. According to the Set interface’s documentation, the iteration order is unspecified for Sets returned by the convenience factory methods—as the outputs show, that order can change between executions.

**Common Programming Error 16.5** Set’s method of throws an IllegalArgumentException if any of its arguments are duplicates.

## Map Interface's Convenience Factory Method of

Lines 20–22 use Map’s convenience factory method of to create an immutable Map<String, Integer>. As with List and Set, Map’s method of has overloads for Maps of zero to 10 key-value pairs. Each pair of arguments (for example, "Monday" and 1 in line 20) represents one key-value pair. For Maps with more than 10 key-value pairs, interface Map provides the method ofEntries (which we discuss momentarily). Line 23 displays the String representation of the Map’s contents. According to the Map interface’s documentation, the iteration order is unspecified for the keys in Maps returned by the convenience factory methods—as the outputs show, that order can change between program executions.

**Common Programming Error 16.6** Map’s methods of and ofEntries each throw an IllegalArgumentException if any of the keys are duplicates.

## Map Interface's Convenience Factory Method ofEntries

Lines 26–39 use the Map convenience factory method ofEntries to create an immutable Map<String, Integer>. Each of this method’s variable number of arguments is the result of a call to Map’s static method entry, which creates and returns a Map.Entry object representing one key–value pair. Line 40 displays the String representation of the Map’s contents. The outputs confirm once again that the iteration order of a Map’s keys can change between program executions.

## 16.15 Wrap-Up

This chapter introduced the Java collections framework. You learned the collection hierarchy and how to use the collections-framework interfaces to program with collections polymorphically. You used classes ArrayList and LinkedList, which both implement the List interface. We presented Java’s built-in interface and class for manipulating queues. You used several predefined methods for manipulating collections. You learned how to use the Set interface and class HashSet to manipulate an unordered collection of unique values. We continued our presentation of sets with the SortedSet interface and class TreeSet for manipulating a sorted collection of unique values. You then learned about Java’s interfaces and classes for manipulating key-value pairs—Map, SortedMap, HashMap and TreeMap. We discussed the Collections class’s static methods for obtaining unmodifiable and synchronized views of collections. Finally, we introduced Java SE 8’s new convenience factory methods for creating immutable Lists, Sets and Maps. For additional information, visit http://docs.oracle.com/javase/8/docs/technotes/guides/collections/.

In Chapter 17, Lambdas and Streams, you’ll use Java SE 8’s functional programming capabilities to simplify collection operations. In Chapter 23, Concurrency, you’ll learn how to improve performance on multi-core systems using Java’s concurrent collections and parallel-stream operations.

## Summary

### Section 16.1 Introduction

- The Java collections framework provides prebuilt data structures and methods to manipulate them.

### Section 16.2 Collections Overview

- A collection is an object that can hold references to other objects.
- The classes and interfaces of the collections framework are in package java.util.
- Interfaces Set and List extend Collection (p. 706), which contains operations for adding, clearing and comparing objects in a collection.

### Section 16.3 Type-Wrapper Classes

- Type-wrapper classes (e.g., Integer, Double, Boolean) enable programmers to manipulate primitive-type values as objects (p. 707). Objects of these classes can be used in collections.

### Section 16.4 Autoboxing and Auto-Unboxing

- Boxing (p. 707) converts a primitive value to an object of the corresponding type-wrapper class. Unboxing (p. 707) converts a type-wrapper object to the corresponding primitive value.
- Java performs boxing conversions and unboxing conversions automatically.

### Section 16.5 Interface Collection and Class Collections

- Collection method iterator (p. 710) obtains a collection’s iterator (p. 708).
- Class Collections (p. 708) provides static methods for manipulating collections.

### Section 16.6 Lists

- Interface List is implemented by classes ArrayList and LinkedList. ArrayList (p. 708) is a resizable-array implementation. LinkedList (p. 708) is a linked list implementation of a List.
