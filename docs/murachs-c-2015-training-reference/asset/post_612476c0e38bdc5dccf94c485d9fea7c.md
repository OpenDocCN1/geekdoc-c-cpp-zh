
## Properties and methods of the Queue<> class

| Property | Description |
|---|---|
| Count | Gets the number of items in the queue. |

| Method | Description |
|---|---|
| Enqueue(object) | Adds the specified object to the end of the queue. |
| Dequeue() | Gets the object at the front of the queue and removes it from the queue. |
| Clear() | Removes all items from the queue. |
| Peek() | Retrieves the next item in the queue without deleting it. |

## Code that uses a queue

```
Queue<string> nameQueue = new Queue<string>();
nameQueue.Enqueue("Boehm");
nameQueue.Enqueue("Martinez");
nameQueue.Enqueue("Murach");
string nameQueueString = "";
while (nameQueue.Count > 0)
    nameQueueString += nameQueue.Dequeue() + "\n";
MessageBox.Show(nameQueueString, "Queue");
```

![](img/71238040e6ebdb807ff663de9d2d2b61_278_0.png)

## Properties and methods of the Stack<> class

| Property | Description |
|---|---|
| Count | Gets the number of items in the stack. |

| Method | Description |
|---|---|
| Push(object) | Adds the specified object to the top of the stack. |
| Pop() | Gets the object at the top of the stack and removes it from the stack. |
| Clear() | Removes all items from the stack. |
| Peek() | Retrieves the next item in the stack without deleting it. |

## Code that uses a stack

```
Stack<string> nameStack = new Stack<string>();
nameStack.Push("Boehm");
nameStack.Push("Martinez");
nameStack.Push("Murach");
string nameStackString = "";
while (nameStack.Count > 0)
    nameStackString += nameStack.Pop() + "\n";
MessageBox.Show(nameStackString, "Stack");
```

![](img/71238040e6ebdb807ff663de9d2d2b61_278_1.png)

## Description

- Queues and stacks provide distinct features that let you process them like lists.
- A queue is sometimes called a first-in, first-out (FIFO) collection because its items are retrieved in the same order in which they were added.
- A stack is sometimes called a last-in, first-out (LIFO) collection because its items are retrieved in the reverse order from the order in which they were added.

## How to work with an array list

Although you'll probably want to use typed lists whenever possible, figure 8-18 shows how to work with an *array list*, the most common untyped collection. This should illustrate both the similarities and differences between typed and untyped lists. For the most part, an array list works like a list. However, since an array list defines an untyped collection, there are a few differences.

First, when you create an object from the ArrayList class, you don't define the type within angle brackets (<>). Instead, each element in an array list is stored as an object type. As a result, any value type you store in an array list must be converted to a reference type. To do that, an object is created and then the value is stored in that object. The process of putting a value in an object is known as *boxing*, and it's done automatically whenever a value type needs to be converted to a reference type. In the first example, for instance, the decimal values in the array named newSalesTotals are converted to object types before they're stored in the array list named salesTotals. The second example is similar except it uses a collection initializer to load the values into the list.

Second, when you retrieve an element from an array list, you must cast the object type to the appropriate data type. In the third example, for instance, the first element in the array list named salesTotal is cast from the object type to the decimal type. The process of getting a value out of the object is known as *unboxing*, and you must write code like this whenever you need to unbox a value.

The rest of the examples work the same as the examples for the List<> class shown in figure 8-14. The only difference is that you must cast an object to the appropriate data type when you retrieve it from an array list. If you compare the examples in this figure to the ones for the List<> class, you'll see that they're very similar. As a result, it's easy to convert code that uses the ArrayList class to code that uses the List<> class and vice versa. Once you understand how to do that, you should be able to convert code from any untyped collection to any typed collection and vice versa.

## The syntax for retrieving a value from an array list

```
({type} arrayName[index])
```

## Code that creates an array list that holds decimal values

```
decimal[] newSalesTotals = {3275.68m, 4398.55m, 5289.75m, 1933.98m};
ArrayList salesTotals = new ArrayList();
foreach (decimal d in newSalesTotals)
    salesTotals.Add(d);
```

## Another way to create the array list

```
ArrayList salesTotals = new ArrayList
{ 3275.68m, 4398.55m, 5289.75m, 1933.98m };
```

## Code that retrieves the first value from the array list

```
decimal sales1 = (decimal) salesTotals[0]; // sales1 = 3275.68
```

## Code that inserts and removes an element from the array list

```
salesTotals.Insert(0, 2745.73m); // insert a new first element
sales1 = (decimal) salesTotals[0]; // sales1 = 2745.73
decimal sales2 = (decimal) salesTotals[1]; // sales2 = 3275.68
salesTotals.RemoveAt(1); // remove the second element
sales2 = (decimal) salesTotals[1]; // sales2 = 4398.55
```

## Code that displays the array list in a message box

```
string salesTotalsString = "";
foreach (decimal d in salesTotals)
    salesTotalsString += d + "\n";
MessageBox.Show(salesTotalsString, "Sales Totals");
```

![](img/71238040e6ebdb807ff663de9d2d2b61_280_0.png)

## Code that checks for an element in the array list and removes it if it exists

```
decimal x = 2745.73m;
if (salesTotals.Contains(x))
    salesTotals.Remove(x);
```

## Code that sorts and searches the array list

```
salesTotals.Sort();
int sales2Index = salesTotals.BinarySearch(sales2);
```

## Description

- The ArrayList class is part of the System.Collections namespace.
- The ArrayList class has the same properties and methods as the List<> class in the System.Collections.Generic namespace. As a result, it’s easy to convert code that uses the ArrayList class to code that uses the List<> class and vice versa.

## Perspective

In this chapter, you’ve learned how to use both arrays and collections for working with groups of related data. You’ve also learned that the .NET Framework provides several different classes that offer useful properties and methods for working with arrays and collections. These include the Array, List<>, SortedList<>, Queue<>, Stack<>, and ArrayList classes.

As you develop your own applications, you need to decide between the use of an array or a collection. Then, if you decide to use a collection, you need to choose the most appropriate type of collection. If you make the right decisions, your code will be easier to write, debug, and maintain.

## Terms

- array
- element
- length
- size
- one-dimensional array
- index
- upper bound
- foreach statement
- foreach loop
- rectangular array
- two-dimensional array
- jagged array
- array of arrays
- immutable
- collection
- mutable
- typed collection
- generics
- untyped collection
- using directive
- list
- collection initializer
- sorted list
- key/value pair
- index initializer
- queue
- stack
- first-in first-out (FIFO)
- last-in first-out (LIFO)
- array list
- boxing
- unboxing

## Exercise 8-1 Use an array and a list

This exercise will guide you through the process of adding an array and a list to the Invoice Total application that you enhanced in the last chapter.

## Open the Invoice Total application

- 1. Open the Invoice Total application that’s in the C:\C# 2015\Chapter 08\InvoiceTotal directory.

## Use an array to store invoice totals

- 2. Declare two class variables: (1) an array that can hold up to five invoice totals and (2) an index that you can use to work with that array.

- 3. Add code that adds the invoice total to the next element in the array each time the user clicks the Calculate button.

- 4. Add code that displays all the invoice totals in the array in a message box when the user clicks the Exit button. To do that, use a foreach loop to loop through the totals and format the message for the message box. Within this loop, you should include an if statement so you only display totals that are not equal to zero.

- 5. Test the program by entering subtotals for up to five invoices and then clicking the Exit button. This should display a dialog box like this one:

![](img/71238040e6ebdb807ff663de9d2d2b61_282_0.png)

- 6. Test the program by entering more than five invoices. When you do, an IndexOutOfRangeException should be thrown. Then, modify the try-catch statement so it handles this exception.

## Sort the invoice totals

- 7. Add code to sort the invoice totals in the array.

- 8. Test the program again to be sure that the message box displays the invoice totals in the correct sequence.

## Modify the program so it uses a list

- 9. Without changing any of the current code, repeat steps 2 through 8 but use a list to hold the totals and add a second foreach loop to format and display the totals stored in the list in a second message box. In other words, display two message boxes: one for the array and one for the list.

- 10. When you’ve got this working right, close the solution.
