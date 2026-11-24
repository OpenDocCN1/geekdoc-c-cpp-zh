
The method headers in Table 5.2 can now be completed by including the type of the strategy/object passed to each method. Table 5.3 shows these changes.

| Header |
| --- |
| public static<E, R> Collection<R> map(MapStrategy<E, R> strategy, Collection<E> c) |
| public static<E> Collection<E> filter(FilterStrategy<E> strategy, Collection<E> c) |
| public static<E> E reduce(ReduceStrategy<E> strategy, Collection<E> c) |

The use of these three strategy interfaces tells the implementer of the iterators that she can expect an object that recognizes the appropriate strategy method (transform, accept, or combine). Likewise, they tell the user of the iterators that he need only supply an object of a class that implements one of these interfaces to use them correctly. We now present the implementation of the iterators, followed by an example application.

As mentioned earlier, the home of the three iterator methods is a new class named Iterators. The simplest method is reduce, which combines a collection of objects into a single object. Here is the code:

```java
public static<E> E reduce(
    ReduceStrategy<E> strategy,
    Collection<E> c){
    for (E element : c)
        baseElement = strategy.combine(baseElement, element);
    return baseElement;
}
```

As you can see, the implementer has no knowledge of the particular operation being used to combine the results, other than its target object (here named strategy) implements the ReduceStrategy interface. In this respect, the method call of strategy.combine is like the call of a formal strategy parameter in a higher-order function.

The map method is slightly more complicated, because it must create a new collection of the same type as the input collection. Fortunately, the Java methods getClass() and newInstance() come to our rescue. The first method returns the class of an object, and the second method returns a new instance of this class, using the class's default constructor. The code must be embedded in Java's try/catch exception-handling syntax for the error checking required by these methods. The code for map follows. The implementation of filter is left as an exercise.

```java
public static<E, R> Collection<R> map(MapStrategy<E, R> strategy,
    Collection<E> c){
try{
    Collection<R> results = c.getClass().newInstance();
    for (E element : c)
        results.add(strategy.transform(element));
    return results;
} catch(Exception e) {
    System.out.println(e);
    return null;
}
}
```

As mentioned earlier, the user of one of our new iterators is responsible for supplying a collection and an instance of the corresponding strategy interface. The programmer could define a new class that implements MapStrategy, FilterStrategy, or ReduceStrategy, but there is no need to go to that trouble. Java allows the programmer to create an instance of an anonymous class at the point of use, in much the same manner as functional programmers create lambda forms. The syntax for this is:

```
new <interface name>(){
<method implementations>
}
```

Table 5.4 shows the MapStrategy interface and an example instantiation. The instantiation transforms an integer value into a double value by taking the square root of the integer.

| Interface | Instantiation |
|---|---|
| public interface MapStrategy<E, R>{ public R transform(E element); } | new MapStrategy<Integer, Double>(){ public Double transform(Integer i){ return Math.sqrt(i); } } |

The next code segment shows a complete application that takes our new iterators for a test drive. Note that two different particular mapping strategies are used, and then one filtering strategy and one reducing strategy. The same code could be used on a set of integers or on any other collection class (like the LinkedStack explored in Section 5.3.2) of integers.

```java
import iterators.*;
import java.util.*;
/*
Tests the map, filter, and reduce iterators with array lists.
Creates strategy objects as anonymous instances of the appropriate interfaces.
*/
public class TestIterators{
static public void main(String[] args){
    // The list contains [1 2 3 4 5 6 7 8]
    List<Integer> list = new ArrayList<Integer>();
    for (int i = 1; i <= 8; i++)
        list.add(i);

    // Compute the square roots
    Collection<Double> squareRoots =
        Iterators.map(new MapStrategy<Integer, Double>(){
        public Double transform(Integer i){
        return Math.sqrt(i);
        }
        }, list);
    System.out.println(squareRoots);

    // Convert to string representations
    Collection<String> stringReps =
        Iterators.map(new MapStrategy<Integer, String>(){
        public String transform(Integer i){
        return i + "";
        }
        }, list);
    System.out.println(stringReps);

    // Keep the even numbers
    Collection<Integer> evens =
        Iterators.filter(new FilterStrategy<Integer>(){
        public boolean accept(Integer i){
        return i % 2 == 0;
        }
        }, list);
    System.out.println(evens);

    // Sum the numbers
    int sum = Iterators.reduce(0, new ReduceStrategy<Integer>(){
    public Integer combine(Integer first, Integer second){
    return first + second;
    }
    }, list);
    System.out.println(sum);
}
}
```

How do our Java versions of map, filter, and reduce stack up against their counterparts in functional languages and in Smalltalk? The functional versions are simple, because they are functions that accept other functions as arguments. There is nothing new to learn here. However, map, filter, and reduce are limited to list collections. The Smalltalk versions are more general, because they are polymorphic over any collections. The syntax of a Smalltalk block is really no more complicated than that of a lambda form. The syntax of the Java versions is slightly more complicated, but much of that complexity can be viewed as boilerplate for the essential equivalent of a lambda form or anonymous block of code. The real benefit of the Java versions, as compared to those of Smalltalk, lies in the static type checking. As always, type errors (the use of a noncollection object or a nonstrategy object) are caught early, at compile time, and all the errors are always caught. This makes the use of map, filter, and reduce virtually foolproof, if a bit cumbersome, in Java.

## 5.4 C++

C++ was originally developed by Bjarne Stroustrup at AT&T Bell Labs (where C was developed) as an extension of C with Simula-like classes, but in the late 1980s and 1990s it grew well beyond its origins into a language containing a large number of features, some object oriented, some not. It is a compromise language in that it contains most of the C language as a subset, as Simula contains Algol60 as a subset. C++ was also designed to be an efficient, practical language, developing out of the needs of its users. As such it became the primary object-oriented language of the early 1990s and remains extremely popular for non-Web applications. Since the first reference manual was published in 1986, many new features have been added, including multiple inheritance, templates, operator overloading, and exceptions. The language has now stabilized since the adoption of an international standard in 1998 (C++98) and as revised in 2003 (C++03). Work is in progress on a new standard (C++0x), whose publication is due near the time this book will be printed.

### 5.4.1 Basic Elements of C++: Classes, Data Members, and Member Functions

C++ contains class and object declarations similar to those of Java. Instance variables and methods are both called members of a class: Instance variables are referred to as **data members**, and methods are referred to as **member functions**. Subclasses are referred to as **derived classes** and superclasses are called **base classes**. One basic difference between C++ and most other object-oriented languages, including Java, is that objects are not automatically pointers or references. Indeed, except for inheritance and dynamic binding of member functions, the **class** data type in C++ is essentially identical to the **struct** (or record) data type of C.

Similar to Java, three levels of protection are provided for class members in C++: public, private, and protected. **Public** members are those accessible to client code, as well as to derived classes. **Protected** members are inaccessible to client code but are still accessible to derived classes. **Private** members are accessible neither to clients nor to derived classes. In a **class** declaration, the default protection is private, while in a **struct** declaration, the default is public. Additionally, the keywords **private**, **public**, and **protected** establish blocks in class declarations, rather than apply only to individual member declarations as in Java:
