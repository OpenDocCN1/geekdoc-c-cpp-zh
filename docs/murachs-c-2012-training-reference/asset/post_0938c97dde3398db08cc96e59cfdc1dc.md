
## A statement that creates a list of string elements

```
List<string> titles = new List<string>();
```

## A statement that creates a list of decimal elements

```
List<decimal> prices = new List<decimal>();
```

## A statement that creates a list of strings with a capacity of 3

```
List<string> lastNames = new List<string>(3);
```

## Common properties and methods of the List<> class

| Indexer | Description |
| --- | --- |
| [index] | Gets or sets the element at the specified index. The index for the first item in a list is 0. |
| Property | Description |
| Capacity | Gets or sets the number of elements the list can hold. |
| Count | Gets the number of elements in the list. |
| Method | Description |
| Add(object) | Adds an element to the end of a list and returns the element's index. |
| Clear() | Removes all elements from the list and sets its Count property to zero. |
| Contains(object) | Returns a Boolean value that indicates if the list contains the specified object. |
| Insert(index, object) | Inserts an element into a list at the specified index. |
| Remove(object) | Removes the first occurrence of the specified object from the list. |
| RemoveAt(index) | Removes the element at the specified index of a list. |
| BinarySearch(object) | Searches a list for a specified index and returns the index for that object. |
| Sort() | Sorts the elements in a list into ascending order. |

## Code that causes the size of a list of names to be increased

```
List<string> lastNames = new List<string>(3);
lastNames.Add("Boehm");
lastNames.Add("Vasquez");
lastNames.Add("Murach");
lastNames.Add("Taylor");    //Capacity is doubled to 6 elements
lastNames.Add("Holland");
lastNames.Add("Steelman");
lastNames.Add("Slikoff");   //Capacity is doubled to 12 elements
```

## Description

- A list is a collection that automatically adjusts its capacity to accommodate new elements.
- The default capacity of a list is 0 elements, but you can specify a different capacity when you create a list. When the number of elements in a list exceeds its capacity, the capacity is automatically doubled.
- The List<> class is in the System.Collections.Generic namespace.

Part 2 of figure 8-14 shows how to use some of the methods of the List<> class to work with the elements in a list. Here, the first example creates a list of decimal values. Unlike the statements you saw in part 1 of this figure, this example uses a collection initializer to assign values to the list. When you use a collection initializer, you don't have to use the Add method to add elements to the list. Instead, you code the elements within braces as shown here.

The second example shows how to use an index to refer to an element in a list. The syntax for doing that is the same as the syntax for referring to an element in an array. You just specify the index in square brackets after the name of the list and the element is returned.

The third example shows how to insert and remove elements from a list. Here, a new element with a decimal value of 2745.73 is inserted at the beginning of the list named salesTotals. As a result, the other four values in the list are pushed down one index. Then, the second element of the list is removed, and the other three values are moved back up one index. The final result is that the first element is replaced with a new element.

The fourth example uses a foreach loop to display the elements in the salesTotals list in a message box. As you can see, this works the same as it does for an array.

The fifth example shows how to use the Contains method to check if the salesTotals list contains an object. If it does, the Remove method is used to remove the object from the list. In this case, the object contains a decimal value of 2745.73. However, this would work regardless of the data type the object contained.

The sixth example shows how you can sort and search the elements in a list. Here, the first statement uses the Sort method to sort the elements in the salesTotals list. Then, the second statement uses the BinarySearch method to search for an element that contains a decimal value of 4398.55.

You should notice in this example that, unlike the Sort method of the Array class, the Sort method of the List<> class is an instance method. Because of that, you call it from the list object. That's true for the BinarySearch method too. Otherwise, these methods work similarly.

## The syntax for retrieving a value from a list

```
listName[index]
```

## Code that creates a list that holds decimal values

```
List<decimal> salesTotals = new List<decimal>()
{ 3275.68m, 4398.55m, 5289.75m, 1933.98m };
```

## Code that retrieves the first value from the list

```
decimal sales1 = salesTotals[0]; // sales1 = 3275.68
```

## Code that inserts and removes an element from the list

```
salesTotals.Insert(0, 2745.73m); // insert a new first element
sales1 = salesTotals[0]; // sales1 = 2745.73
decimal sales2 = salesTotals[1]; // sales2 = 3275.68
salesTotals.RemoveAt(1); // remove the second element
sales2 = salesTotals[1]; // sales2 = 4398.55
```

## Code that displays the list in a message box

```
string salesTotalsString = "";
foreach (decimal d in salesTotals)
    salesTotalsString += d.ToString() + "\n";
MessageBox.Show(salesTotalsString, "Sales Totals");
```

![](img/02fb839fef7d0d6dbcc9389ed7c298da_262_0.png)

## Code that checks for an element in the list and removes it if it exists

```
decimal x = 2745.73m;
if (salesTotals.Contains(x))
    salesTotals.Remove(x);
```

## Code that sorts and searches the list

```
salesTotals.Sort();
int sales2Index = salesTotals.BinarySearch(sales2);
```

## A message box that displays the results of the sort and search operation

![](img/02fb839fef7d0d6dbcc9389ed7c298da_262_1.png)

## How to work with a sorted list

You can also implement a collection by using the SortedList<> class that's described in figure 8-15. Since the SortedList class exists in both the System.Collections and System.Collections.Generic namespaces, you need to make sure to code the correct using statement when working with the SortedList<> class. The examples in this figure work with the SortedList<> class from the System.Collections.Generic namespace.

A sorted list is useful when you need to look up values in the list based on a key value. If, for example, a sorted list consists of item numbers and unit prices, the keys are the item numbers. Then, the list can be used to look up the unit price for any item number. Each item in a sorted list is actually a KeyValuePair<> structure that consists of two properties: Key and Value. Here, the Value property can store value types or reference types.

Like a list, you can set the initial capacity of a sorted list by specifying the number of elements in parentheses when the list is created. Then, if the number of elements in the list exceeds the capacity as the program executes, the capacity is automatically doubled.

The first example in this figure shows one way to create and load a sorted list. When you add an element to a sorted list, you specify the key along with the value associated with that key. In this example, the keys are the names of employees, and the values are the sales totals for those employees. Note that although the keys in this list are added in alphabetical order, a sorted list automatically sorts itself by key values regardless of the order in which the elements are added.

The second example shows another way to create and load the same sorted list. Here, instead of using the Add method to add elements to the list, a collection initializer is used. Notice that because each element of a sorted list consists of two values, each element is enclosed in braces within the outer braces.

The third example shows how to look up a value in a sorted list based on a key. Here, a value of “Lewis” is specified as the key for the element. As a result, this key returns a decimal value of 5289.75.

The fourth example creates a string that contains the keys and values in a sorted list. To start, it declares and initializes the string. Then, it uses a foreach loop to retrieve each KeyValuePair in the sorted list. Within the foreach loop, it uses the Key and Value properties of the KeyValuePair structure to access each element’s key and value. In this example, a tab character is placed between the key and the value and a new line character is placed after the key/ value pair.

Since a sorted list makes it easy to look up a key and return its corresponding value, it’s the ideal collection to use when you need to do this type of lookup. It would be much more difficult to perform the same task with a regular list. However, a regular list works fine when you need to look up an element by an index.
