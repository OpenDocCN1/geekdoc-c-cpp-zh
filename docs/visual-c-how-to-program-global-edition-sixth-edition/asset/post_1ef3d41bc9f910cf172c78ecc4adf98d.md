
```csharp
PrintList(list1); // display list1 elements

Console.WriteLine("\nDeleting strings between BLACK and BROWN\n");
RemoveItemsBetween(list1, "BLACK", "BROWN");

PrintList(list1); // display list1 elements
PrintReversedList(list1); // display list in reverse order
}

// display list contents
private static void PrintList<T>(LinkedList<T> list)
{
    Console.WriteLine("Linked List: ");

    foreach (var value in list)
    {
        Console.WriteLine("{0} ", value);
    }

    Console.WriteLine();
}

// concatenate the second list on the end of the first list

private static void Concatenate<T>(
    LinkedList<T> list1, LinkedList<T> list2)
{
    // concatenate lists by copying element values
    // in order from the second list to the first list
    foreach (var value in list2)
    {
        list1.AddLast(value); // add new node
    }
}

// locate string objects and convert to uppercase
private static void ToUppercaseStrings(LinkedList<string> list)
{
    // iterate over the list by using the nodes
    LinkedListNode<string> currentNode = list.First;

    while (currentNode != null)
    {
        string color = currentNode.Value; // get value in node
        currentNode.Value = color.ToUpper(); // convert to uppercase
        currentNode = currentNode.Next; // get next node
    }
}

// delete list items between two given items
private static void RemoveItemsBetween<T>(
    LinkedList<T> list, T startItem, T endItem)
{
    // get the nodes corresponding to the start and end item
    LinkedListNode<T> currentNode = list.Find(startItem);
    LinkedListNode<T> endNode = list.Find(endItem);

    // remove items after the start item
    // until we find the last item or the end of the linked list
    while ((currentNode.Next != null) && (currentNode.Next != endNode))
    {
        list.Remove(currentNode.Next); // remove next node
    }
}

// display reversed list
private static void PrintReversedList<T>(LinkedList<T> list)
{
    Console.WriteLine("Reversed List:");
    // iterate over the list by using the nodes
    LinkedListNode<T> currentNode = list.Last;
    while (currentNode != null)
    {
        Console.Write("{0} ", currentNode.Value);
        currentNode = currentNode.Previous; // get previous node
    }
    Console.WriteLine();
}
```

Linked list:
black yellow green blue violet silver gold white brown blue gray
Converting strings in list1 to uppercase

Linked list:
BLACK YELLOW GREEN BLUE VIOLET SILVER GOLD WHITE BROWN BLUE GRAY
Deleting strings between BLACK and BROWN

Linked list:
BLACK BROWN BLUE GRAY
Reversed List:
GRAY BLUE BROWN BLACK

### Fig. 21.5 | Using LinkedLists. (Part 3 of 3).

Lines 16–25 create LinkedLists of strings named list1 and list2 and fill them with the contents of arrays colors and colors2, respectively. LinkedList is a generic class that has one type parameter for which we specify the type argument string in this example (lines 16 and 25).

### LinkedList Methods AddLast and AddFirst

We demonstrate two ways to fill the lists. Lines 19–22 use the foreach statement and method AddLast to fill list1. The AddLast method creates a new LinkedListNode (with

the node's value available via the Value property) and appends this node to the end of the list. There's also an AddFirst method that inserts a node at the beginning of the list.

Line 25 invokes the constructor that takes an IEnumerable<T> parameter. All arrays implement the generic interfaces IList<T> and IEnumerable<T> with the array's element type as the type argument, so a string array implements IEnumerable<string>. Thus, colors2 is an IEnumerable<string> and can be passed to the LinkedList<string> constructor to initialize LinkedList. This constructor copies array colors2's contents into list2.

### Methods That Test Class LinkedList

Line 27 calls generic method Concatenate (lines 55–64) to append all elements of list2 to the end of list1. Line 28 calls method PrintList (lines 42–52) to output list1's contents. Line 31 calls method ToUppercaseStrings (lines 67–78) to convert each string element to uppercase, then line 32 calls PrintList again to display the modified strings. Line 35 calls method RemoveItemsBetween (lines 81–94) to remove the elements between "BLACK" and "BROWN"—not including either. Line 37 outputs the list again, then line 38 invokes method PrintReversedList (lines 97–111) to display the list in reverse order.

### Generic Method Concatenate

Generic method Concatenate (lines 55–64) iterates over its second parameter (list2) with a foreach statement and calls method AddLast to append each value to the end of its first parameter (list1). The LinkedList class's enumerator loops over the values of the nodes, not the nodes themselves, so the iteration variable is inferred to be of the LinkedList's element type T. Notice that this creates a new node in list1 for each node in list2. One LinkedListNode cannot be a member of more than one LinkedList. If you want the same data to belong to more than one LinkedList, you must make a copy of the node for each list to avoid InvalidOperationExceptions.

### Generic Method PrintList and Method ToUppercaseStrings

Generic method PrintList (lines 42–52) similarly uses a foreach statement to iterate over the values in a LinkedList, and outputs them. Method ToUppercaseStrings (lines 67–78) takes a linked list of strings and converts each string value to uppercase. This method replaces the strings stored in the list, so we cannot use a foreach statement as in the previous two methods. Instead, we obtain the first LinkedListNode via the First property (line 70) and use a sentinel-controlled while statement to loop through the list (lines 72–77). Each iteration of the while statement obtains and updates the contents of currentNode via property Value (line 74), using string method ToUpper to create an uppercase version of the string (line 75). Then line 76 moves to the next node in the list by assigning to currentNode the value of currentNode.Next, which refers to the LinkedList's next node. The Next property of the LinkedList's last node is null, so when the while statement iterates past the end of the list, the loop exits.

### Method ToUppercaseStrings Is not a Generic Method

It does not make sense to declare ToUppercaseStrings as a generic method, because it uses the string-specific methods of the values in the nodes.

**Software Engineering Observation 21.1**
For maximal code reuse, define methods with generic type parameters whenever possible.

### Generic Method RemoveItemsBetween

Generic method RemoveItemsBetween (lines 81–94) removes a range of items between two nodes. Lines 85–86 obtain the two “boundary” nodes of the range by using method Find, which performs a linear search on the list and returns the first node that contains a value equal to Find’s argument, or null if the value is not found. We store the node preceding the range in local variable currentNode and the node following the range in endNode.

Lines 90–93 remove all the elements between currentNode and endNode. Each iteration of the loop removes the node following currentNode by invoking method Remove (line 92), which takes a LinkedListNode, splices it out of the LinkedList, and fixes the references of the surrounding nodes. After the Remove call, currentNode’s Next property now refers to the node following the node just removed, and that node’s Previous property refers to currentNode. The while statement continues to loop until there are no nodes left between currentNode and endNode, or until currentNode is the last node in the list. An overloaded version of method Remove performs a linear search for a specified value and removes the first node in the list that contains it.

### Method PrintReversedList

Method PrintReversedList (lines 97–111) displays the list backwards by navigating the nodes manually. Line 102 obtains the last element of the list via the Last property and stores it in currentNode. The while statement in lines 104–108 iterates through the list backwards by assigning to currentNode the value currentNode.Previous (the previous node in the list). The loop terminates when currentNode.Previous is null. Note how similar this code is to lines 70–77, which iterated through the list from the beginning to the end.

## 21.6 C# 6 Null Conditional Operator ?[]

Section 13.9 introduced nullable types and C# 6’s null-conditional operator (?.), which checks whether a reference is null before using it to call a method or access a property. C# 6 provides another null-conditional operator, ?[], for arrays and collections that support the [] indexing operator.

Assume that class Employee has a decimal Salary property and that an app defines a List<Employee> named employees. The statement

```
decimal? salary = employees?[0]?.Salary;
```

uses both null-conditional operators and executes as follows:

- First the ?[] operator determines whether employees is null. If so, the expression employees?[0]?.Salary short circuits—that is, it terminates immediately—and the expression evaluates to null. In the preceding statement, this is assigned to the nullable decimal variable salary. If employees is not null, employees?[0] accesses the element at position 0 of the List<Employee>.
- Element 0 could be null or a reference to an Employee object, so we use the ?. operator to check whether employees?[0] is null. If so, once again the entire expression evaluates to null, which is assigned to the nullable decimal variable salary; otherwise, the property Salary’s value is assigned to salary.

Note in the preceding statement that salary must be declared as a nullable type, because the expression employees?[0]?.Salary can return null or a decimal value.
