
The problem is that in most programming languages, including Java, arrays have a fixed size; once they are initialised, they have the same number of elements throughout. To add more elements it is necessary to create a new, larger array and to copy the elements between the two. If elements are removed, the array will still occupy the same amount of memory space, which can be wasteful, especially in large and complex programs. Of course, a smaller array can be created and the elements copied but this can be time consuming. Something a little more sophisticated is needed if the size of a collection is going to change. In general terms, most programming languages provide some such collection, known as a list.

A Java ArrayList is just such a structure. It allows the programmer to dynamically allocate more storage should the number of elements grow, and reduce the allocation should fewer elements be needed for some reason. There are also plenty of handy functions available for searching and so on.

It shouldn't come as a surprise that an array list is defined as a class, and the useful functions are methods. One effect of this is that this section is also an introduction to using the Java built-in classes, and a reminder of the importance of delving in the API for the required documentation.

The API documentation can be found a few clicks away from `http://java.sun.com/`. The documentation first provides a list of the standard Java packages and then `ArrayList` is found in the `java.util` package, so a bit of scrolling is required. Clicking through to the `java.util` page gives (among other things) a list of all the classes in package `java.util`. Clicking on `ArrayList` provides all we could possibly want to know about array lists. Much of this is intended more for programmers planning to implement a Java system; the important bit for our purposes is the list of methods a little way down.

You can read all this at your leisure. You could also have a look round for other classes that might be useful; `Vector`, for example, is another class for storing collections.

We have seen that `ArrayList` is part of the `java.util` package, so if a program is planning to use an array list it is necessary to add the import statement

```
import java.util.ArrayList;
```

to the start of any program. Now let's use one.

## Creating an array list

The documentation also reveals that the constructor for this class is overloaded. We'll make do with just two of these constructors; an array list can be created with an initial default capacity of 10, or it can be created with some other capacity.

The format for using the first version is as you should have come to expect by now:

```
ArrayList <identifier> = new ArrayList();
```

and the second is only slightly different:

```
ArrayList <identifier> = new ArrayList<capacity>();
```

As with any other object, an array list is referred to by an identifier. This declaration calls the appropriate constructor which takes care of allocating the correct amount of memory. So:

```
ArrayList myArrayList = new ArrayList(4);
```

creates an empty ArrayList called myArrayList, which can initially hold four elements. While this:

```
ArrayList myArrayList = new ArrayList();
```

might intuitively appear to create an array list with no capacity, but actually (according to the API documentation) creates one that can initially hold 10 elements.

## Adding elements

Array lists (which we will now simply call lists) can store elements of any type, provided that they are objects. This means that it is complicated (but possible) to use lists for the base types, so we'll use the simplest object type we have – String – in these examples. We'll use a simple list of names, declared:

```
ArrayList names = new ArrayList();
```

Elements are added to a list using the add method, and once again this is overloaded. The default is for the newly added element to appear on the end of the list. For example:

```
names.add("Elvis");
```

will add a String object with the value "Elvis" to the end of names. It is also possible to specify where in the list you wish the new element to be inserted. For example:

```
names.add(0, "Buddy");
```

will add the String object, "Buddy", to index 0 of names, right at the start. If there is no space in the list for a new element it will grow automatically. If an element is added at a particular place all the other elements will automatically shuffle along to make room, and the list will grow if needed. It is really rather neat.

You can actually add objects of any type to an ArrayList – they are treated internally as being different instances of the same class, even though to the program they may be wildly different. Unfortunately this means that int, char, double, and so on, cannot be added directly to an ArrayList, as they are not objects. We will discuss how they can be indirectly added later on.

But first we should take a look at what is in our list.

## Displaying the array list

There is no handy method to print out a list, so we have to resort to the strategy used for arrays and use a loop. The size method will provide the number of elements in the list, so the loop is determinate. We also need a method for extracting a particular element; the API documentation reveals that this is called get().

The loop to display the list is then very similar to the ones we used to print out an array:

```
System.out.println("The list now contains:");
for (int i = 0; i < names.size(); i++) {
    System.out.println(i + ": " + names.get(i));
}
```

And running this would reveal that the names list currently contains:

```
0 Buddy
1 Elvis
```

## Deleting elements

A list can change size during the running of a program. We've discussed how to make it larger, so it would make sense to talk about how to remove elements. There are two possibilities here:

- We want to remove a particular element, no matter where it happens to be in the list.
- We want to remove the element at a particular location, no matter what element is stored there.

There is a method, imaginatively named remove, which can be used in the second of these two ways. This:

```
names.remove(0);
```

will remove the String object that is stored in the “0-th” (that is the first) element of names if it exists.

Removing a particular element no matter where it is in the list is a little more complicated, 2 and is a two-stage process. The first stage is to find the index required using the indexOf method:

```
int position = names.indexOf("Elvis");
```

and then this value is used to remove the element:

```
names.remove(position);
```

Of course these two steps can be combined:

```
names.remove(names.indexOf("Elvis"));
```

In either case it is only the first element with this value that is removed.

Finally, if we want to be drastic, there is a method to remove all the elements in a list. This:

```
names.clear();
```

will erase every element currently belonging to names.

## Changing elements

If we want to simply change an existing element, we can use the set method:

```
names.set(0, "Cilla");
```

will change the first element of the ArrayList to match the String "Cilla". This means that we only require one operation to change an element, rather than the two that would otherwise be needed (remove an element, insert its replacement at the corresponding location).

2 If you check the documentation for the Vector class you will see that it has an overloaded version of remove that does this in just one step.

## Other methods

The documentation also describes a few other methods that can come in useful:

- contains – returns true if an element is found in the list.
- isEmpty – returns true if the list is empty.
- lastIndexOf – returns the last index of a value (compare this with indexOf used above).

There are a few more – check the documentation for details.

## Using elements

Using an element of a list is a little more complicated than using an element of an array; in a way this is the trade-off for all the neat functions. Elements of a list cannot be referenced in the same way as those of an array, as they do not use the same notation in Java. The syntax that is required can look a little odd at first.

The element at a given position is found as follows:

```
String aString = (String)names.get(2);
```

which will cause the String aString to refer to the object stored in the third element of the list. This String may seem a little strange at first, but it is actually an example of casting (which you met earlier – casting from a double to an int, for example).

The notation tells the compiler that we wish to treat the object accessed in this way as a String. Internally, an ArrayList treats all its elements as if they belonged to a single class, called Object. This means that objects of different types (Duck and String, for example) can be stored in the same ArrayList. This is very neat and can be very powerful but it also means that we have to explicitly tell the compiler how we want to treat each object we access within the list. So if the element were a Duck object and was in a list called ducks, we would use the statement:

```
Duck aDuck = (Duck)ducks.get(2);
```

We need to be careful here, as if we attempt to cast to the wrong object type, we can end up with all sorts of weird happenings, ranging from malfunctioning code to compiler errors. With this in mind, it is usually safer to restrict an ArrayList to storing a single object type, thereby avoiding such errors. In any case storing several object types in an ArrayList brings other problems. For example, it is not easy to search for a particular object – usually you are required to use methods of a class to determine whether this is the object you are looking for. The lists also become harder to sort, and any objects in the list, which do not override the default toString method, can cause problems with any output required.

As a final word on ArrayLists, we have seen that base types – int, char, and so on – cannot be added directly to a list, as they are not objects. The designers of Java have seen that this sort of situation may well arise and cause problems, so they have provided a solution, known as a wrapper class. This is a way of encapsulating a primitive value in an object, so it can then be manipulated in the same way as any other object.

The wrapper class for int is Integer, that for char is Character, that for double is Double, and that for boolean is Boolean (we are unlikely to use
