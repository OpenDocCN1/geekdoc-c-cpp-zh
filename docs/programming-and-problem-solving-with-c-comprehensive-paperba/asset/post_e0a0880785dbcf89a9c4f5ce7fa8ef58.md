
| ID | Name |
|---|---|
| 001 | Ziggle |
| 204 | Jones |
| 317 | Applebee |
| 801 | Worton |
| 901 | Gomez |

Sorted by ID#

| ID | Name |
|---|---|
| 317 | Applebee |
| 901 | Gomez |
| 204 | Jones |
| 801 | Worton |
| 001 | Ziggle |

Sorted by name

FIGURE 13.1 List Sorted by Two Different Keys

| ID | Name |
|---|---|
| 001 | Applebee |
| 201 | Gomez |
| 317 | Gomez |
| 801 | Ziggle |
| 901 | Ziggle |

Duplicate keys

| ID | Name |
|---|---|
| 317 | Applebee |
| 901 | Gomez |
| 204 | Jones |
| 801 | Worton |
| 001 | Ziggle |

Unique keys

FIGURE 13.2 List with Duplicate Keys and List with Unique Keys

whom are we designing the ADT? We may be designing it for ourselves to keep in our library of classes. We may be designing it for others to use in a team project. In our discussion, we use the terms “client” and “user” interchangeably, as we sometimes think of them as referring to the people writing the software that uses the class, rather than the software itself.

Let’s think about what kinds of operations we might need to do-a-to list. Ideally, we start with an empty list each morning and add things to it. Of course, there might also be items on the list left over from the previous day. As we accomplish a task on the list, we cross it off. We want to check whether an item is already on the list. We need to be able to check whether we can add one more item to the list. We also want to check whether the list is empty (we wish!). We ask how many things we have left to do. We go through the list one item at a time, looking for things to do.

Let’s translate these observations into operations (responsibilities) for the list. Notice that constructors are obvious because they are prefaced by “create.” Knowledge observers have a “get” shown, and Boolean observers are prefaced with “is.” Likewise, the choice of identifier for transformers gives their type away: “add” and “remove.” Note that this is our first experience with using an iterator, an operation that allows us to access the items in a structure one at a time.

## Type

## Domain

Each instance of type `List` is a collection of up to `MAX_LENGTH` components, each of type `ItemType`.

## Operations

- Create an initially empty list.
- Is the list empty?
- Is the list full?
- Get the current length of the list.
- Insert an item into the list.
- Delete an item from the list.
- Is an item in the list?
- Iterate through the list, returning each item in turn.

This list of operations differs somewhat from the one listed for the IntList ADT that we defined in Chapter 12. First, we have thought about the operations we might need within the context of a specific example. Second, we have used the object-oriented form of operations, in which the name gives an indication of exactly what the operation does. From this representation of our ADT, we can begin to form the specification for the class that will eventually implement the List ADT.

## Refining Responsibilities

Let's go back through the responsibilities, refining them and converting them into function headings. Because we are designing a general-purpose class, we will ask simplified questions that exemplify how we believe the class may be employed. Because the class is intended for widespread use, we should pay special attention to the documentation right from the design stage.

The observers, the tests for full and empty lists, and returning the number of items need no further discussion. Here are their function headings with the appropriate documentation:

```
bool IsEmpty() const;
// Post: Returns true if list is empty; false otherwise

bool IsFull() const;
// Post: Returns true if list is full; false otherwise

int GetLength() const;
// Post: Returns the length of the list
```

The observer that checks whether an item is in the list must take the item as a parameter.
Calling this method isThere makes sense.

```
bool IsThere(ItemType item) const;
// Post: Returns true if item is in the list and false otherwise
```

In designing the transformers, we must make some decisions. For example, do we allow duplicates in our list? This choice has implications for removing items as well as adding items. If we allow duplicates, what do we mean by “deleting an item”? Do we delete just one copy or all of them? Because this chapter focuses on algorithms, for now we just make a decision and design our algorithms to fit that decision. We will examine the effects of other choices in the exercises.

Let's allow only one copy of an item in the list. This decision means that deleting an item removes just one copy. But do we assume that the item to be deleted is in the list? Is it an error if it is not? Or does the deletion operation mean “delete, if there”? Let's use the last meaning.

We now incorporate these decisions into the documentation for the method headings.

```
void Insert(ItemType item);
// Pre: List is not full and item is not in the list
// Post: item is in the list and length has been incremented

void Delete(ItemType item);
// Post: item is not in the list
```

The iterator allows the user to see each item in the list one at a time. Let's call the method that implements the “Get next item” responsibility GetNextItem. The list must keep track of the next item to return when the iterator is called. It does so with a data member that records the position of the next item to be returned. The constructor initializes this position to 0, and it is incremented in GetNextItem. The client could use the length of the list to control a loop. Another approach is to provide an observer HasNext that asks if the list contains another item that has not been seen. Let's use this second approach and explore the first approach in the exercises. Because invoking GetNextItem when HasNext is false causes an error, we must state the assumption in the documentation that there is an item to be accessed when GetNextItem is called.

What happens if a user adds or removes an item in the middle of an iteration? Nothing good, you can be sure! Depending on whether an insertion or deletion occurs before or after the iteration point, our iteration loop could end up skipping or repeating items.

We have several choices in how we handle this possibly dangerous situation. The list can handle this situation by resetting the current position when we are adding or deleting items, or it can disallow transformer operations while an iteration is taking place. We choose the latter option here by way of an assumption in the documentation. In case the user wants to restart an iteration, let's provide a ResetList method that reinitializes the current position.

```
void ResetList();
// The current position is reset to access the first item in the list
bool HasNext()
// Returns true if there is another item to be returned; false
// otherwise
```

```
ItemType GetNextItem();
// Assumptions: No transformers are called during the iteration.
// There is an item to be returned; that is, hasNext is true when
// this method is invoked
// Pre: ResetList has been called if this is not the first iteration
// Post: Returns item at the current position.
```

All we have left to write is the constructor.

```
List();
// Constructor
// Post: Empty list has been created
```

## Data Representation

As defined in Chapter 11, a one-dimensional array is a built-in data structure that consists of a fixed number of homogeneous components. One use for an array is to store a list of values. A list then is made up of an array of values and an integer variable length that says how many list elements are stored in the array. Let's call our array data. The class construct is used to encapsulate the length and the array of values. From our previous discussion of GetNextItem, we know that the list must contain a variable that indicates where in the list the next item is to be found in an iteration. Because we are working with arrays, we assume that this variable will be an integer index. Let's call it currentPos.

In FIGURE 13.3, you can see that the array goes from data[0] through data[MAX_LENGTH-1], but the list elements stored in the array go from data[0] through data[length-1]. The number of places in the array is fixed, but the number of values in the list that is stored there may vary.

We can use a C++ class named List to represent the List ADT in our programs. For the concrete data representation, we use three items: a one-dimensional array to hold the list items, an int variable that stores the current length of the list, and an int variable that is used for iteration. When we compile the List class, we need to supply definitions for MAX_LENGTH and ItemType, the type of the items in the list.

```
const int MAX_LENGTH = // Maximum possible number of
                       // components needed
typedef ItemType;    // Type of each component
                       // (a simple type or the
                       // string class)
```

Here is the complete specification for the class List that implements the ADT List. For this implementation, we use a MAX_LENGTH of 100 and an ItemType of string.

![](img/072322c3be4443731901ac3fb2a79d1a_695_0.png)

FIGURE 13.3 The Structure of the List Class
