```
Display list contents with counter-controlled loop: yellow red
Display list contents with enhanced for statement: yellow red
List with two new elements: yellow red green yellow
Remove first instance of yellow: red green yellow
Remove second list element (green): red yellow
"red" is in the list
Size: 2
```

# Fig. 7.24 | Generic ArrayList<E> collection demonstration. (Part 3 of 3.)

The add method adds elements to the ArrayList (lines 10–11). The add method with one argument appends it to the end of the ArrayList. The add method with two arguments inserts a new element at the specified position. The first argument is an index. As with arrays, collection indices start at zero. The second argument is the value to insert at that index. The indices of all subsequent elements are incremented by one. Inserting an element is usually slower than adding an element to the end of the ArrayList.

Lines 18–20 display the items in the ArrayList. Method size returns the number of elements currently in the ArrayList. Method get (line 19) obtains the element at a specified index. Lines 23–24 display the elements again by invoking method display (defined at lines 45–54). Lines 26–27 add two more elements to the ArrayList, then line 28 displays the elements again to confirm that the two elements were added to the end of the collection.

The remove method is used to remove an element with a specific value (line 30). It removes only the first such element. If no such element is in the ArrayList, remove does nothing. An overloaded version of the method removes the element at the specified index (line 33). When an element is removed, the indices of any elements after the removed element decrease by one.

Line 38 uses the contains method to check if an item is in the ArrayList. The contains method returns true if the element is found in the ArrayList, and false otherwise. The method compares its argument to each element of the ArrayList in order, so using contains on a large ArrayList can be inefficient. Line 41 displays the ArrayList's size.

# Diamond (<>) Notation for Creating an Object of a Generic Class

Consider line 8 of Fig. 7.24:

```
ArrayList<String> items = new ArrayList<String>();
```

Notice that ArrayList<String> appears in the variable declaration and in the class instance creation expression. The diamond (<>) notation simplifies statements like this. Using <> in a class instance creation expression for an object of a generic class tells the compiler to determine what belongs in the angle brackets. The preceding statement can be written as:

```
ArrayList<String> items = new ArrayList<>();
```

When the compiler encounters the diamond (<>) in the class instance creation expression, it uses the declaration of variable items to determine the ArrayList's element type (String)—this is known as inferring the element type.