
this last one however). These classes are created by taking the corresponding primitive value as a parameter, and can then be manipulated via methods. It works like this:

```
ArrayList numbers = new ArrayList ();
Integer myInteger = new Integer (2);
numbers.add (myInteger);
```

Compare this with the following, which is not allowed:

```
ArrayList numbers = new ArrayList ();
int myInteger = 2;
numbers.add (myInteger); // Not Allowed!
```

To extract the int value from this Integer object, the intValue method is provided:

```
int iVal = myInteger.intValue (); // iVal becomes 2
```

So an int value can be encapsulated (or wrapped) in an object, and that int value can later be extracted from that object. Now you should be able to use array lists to store lists of numbers (but you might well decide that arrays are less bother). The same approach works with the corresponding methods for the Character and Double classes:

```
Double myDouble = new Double (3.14159265);
double dVal = myDouble.doubleValue (); // dVal = 3.14159265
Character myCharacter = new Character ('x');
char cVal = myCharacter.charValue (); // cVal = 'x'
```

## Collections as parameters

It is quite common for collections to be passed to methods as parameters. Array lists are objects and are therefore passed by reference, as explained in the previous chapter. Arrays, which are not really objects or base classes are a little more complicated; this quick section explains why.

Here is probably best illustrated with an example, so here is a description for example, we might want to write a method which is admittedly not very useful, but it's conceptually we're after here just trebles the integer value passed to it; but the value is not returned. It looks like this:

```
public void treble (int val)
{
    val *= 3;
}
```

Suppose for some reason a program is needed to treble all the elements of an integer array, an attempt to do this might be:

```
int numbers[] = { 1, 2, 3, 4, 5 };
for (int i = 0; i < numbers.length; i ++) {
    treble (numbers[i]);
}
```

Now, this code will compile and run, but it won't achieve very much; it would turn out that the array remains unchanged. To understand why this is, remember that primitive types are always passed by value, while object types are passed by reference. In this example, every time the `treble` method is called, a single primitive value is passed as a parameter. So it is the value of this primitive that is copied and the method trebles this copy. There is no change to the original.

An alternative approach would be to rewrite the method so that it took the whole array as a parameter. This method might be written:

```java
public void trebleArray( int array[] )
{
   for( int i = 0; i < array.length; i ++ ) {
      array[i] *= 3;
   }
}
```

The code to call the method would also require a quick rewrite:

```java
int numbers[] = { 1, 2, 3, 4, 5 };
trebleArray( numbers );
```

This would work as required, and the array would contain the expected values { 3, 6, 9, 12, 15 }.

This works because for the purposes of method calls, an array is passed as if it were an object – by reference. This means that in the example above, the array which is manipulated by the `trebleArray` method is actually the array passed to the method initially. As no copy is made (and so the same memory locations are used), the calculations performed by the method actually affect the array directly.

An array in Java is a strange beast. It isn't a primitive data type as such – you can't declare something as an array type (as you can just declare an `ArrayList`), it must be declared as an array of values of the same type. However, it isn't quite an object in that you don't initialise an array in the same way as a `Duck`, for example, and there are no array methods (the `array.length` notation is more like an attribute of an array and has no brackets).

This is a subtle but important concept, which can be used to write elegant programs, but can also cause elusive logic errors within your code if you're not careful.

Now we can move on to look at a very common operation on collections – sorting.

## Sorting

While collections of objects are often useful, it is a frequent requirement of a program to sort the elements of a collection into some meaningful order. Once the values are stored in some suitable collection, it is fairly easy to sort them into whatever order you choose. Some of Java's built-in classes provide method to sort the values automatically, but `ArrayList` doesn't and so they, like arrays, have to be sorted “by hand”³.

3 This is not strictly true – the Collections class (in package `java.util`) provides a static method called `sort`, which will sort an `ArrayList`, and other types of collection. Read about it in the API documentation or elsewhere on the web, and try it out for yourself.

Collections are sorted by using what are known as sorting algorithms. There are many different algorithms, some simple, some complex, some efficient, and some slow. Entire books have been written on the subject, so we won’t be blazing any trails in this section. Suffice to say that the examples you will be using and the programs you will write later are simple, and do not contain huge amounts of data, so simple algorithms will be more than satisfactory.

In most books of learning to program, in whatever language, the first sorting algorithm to be introduced is one called Bubblesort, and this is the algorithm we will be using. It is not the most efficient algorithm, but the code is easy to write and understand. In any case, describing Bubblesort in a book about programming is such a fine tradition that it should obviously be included here.

First, we’ll explain how the algorithm works, and then we’ll illustrate this with an attempt to use it to sort an array. Bubblesort will work the same way with any sort of data provided that, obviously, the values can be compared in some way. For the moment, we’ll use integers to keep things simple.

The basic idea of Bubblesort is that we step through a list of values (usually numbers or strings), and compare each pair of adjacent elements with one another, according to some comparison rule. If the elements in the pair are in the wrong order, they are swapped over, and we move on to compare the next two items. So the higher values are shifted towards the end of the list, and the lower values towards the beginning.

It may be best to think of this process with a list of numbers. Let’s suppose that we want to sort this list of integers into ascending order. The comparison required is simply “less than”, so if the number on the left is less than the number on the right they are in the correct order. The list initially is:

```
8 9 6 4 3
```

In the first step, the first two items (8 and 9) are compared, and found to be in the correct order. So the list remains unchanged. Next the 9 and 6 are compared, found to be in the wrong order, so they are swapped, making the list look like this:

```
8 6 9 4 3
```

Next the third pair of items – 9 and 4 – are compared, found to be in the wrong order, and swapped:

```
8 6 4 9 3
```

and finally, the 9 and 3 will be swapped after the final comparison:

```
8 6 4 3 9
```

So we say that the highest value has “bubbled” its way to the end of the list, hence the name of the algorithm. In fact, the highest value is guaranteed to find its way to the end of the list after the first set of comparisons. Try it and see!

Of course the list is not sorted yet. The algorithm must be applied again; in fact, the algorithm must be applied until the list is correctly sorted.

Continuing, the second set of comparisons would proceed as follows:

```
6 8 4 3 9 (8 and 6 compared and swapped)
6 4 8 3 9 (8 and 4 compared and swapped)
6 4 3 8 9 (8 and 3 compared and swapped)
6 4 3 8 9 (8 and 9 compared, no swap required)
```

So now the second highest number, 8, has bubbled to the end of the list.
