# Problem-Solving Case Study

objects, which should be ordered by time. That's okay; we have a `SortedList` class we can use. Uh oh, on second thought, it really isn't okay. The `SortedList` operations compare items using the relational operators, but our `TimeOfDay` class only supports a `ComparedTo` function that returns values of `RelationType`. If we are going to have a sorted list of objects of class `Entry`, we must add to the class a `ComparedTo` function that compares `TimeOfDay` objects. Then we need to change the `SortedList` implementation to use the `ComparedTo` operation instead of the relational operators.

As it stands now, there is only one parameterized constructor for class `Entry`, which takes parameters representing the separate parts of a name and time, so that it can build `Name` and `TimeOfDay` objects internally. Let's include a second parameterized constructor that takes already instantiated objects as parameters. Here are the prototypes for the new functions:

```
Entry(Name newName, TimeOfDay newTime);
// Creates an Entry object with newName as the name attribute and
// newTime as the time attribute
//
name = newName;
time = newTime;
}
RelationType ComparedTo(Entry otherEntry);
// Compares time with entry.time
// Post: Return value is
// BEFORE if time comes before entry.time;
// SAME if time is the same as entry.time;
// AFTER if time comes after entry.time.
//
return (time.ComparedTo(otherEntry.time));
}
```

SORTED LIST: Is our current `SortedList` class useless? No; we must rewrite the functions that require comparisons: `Insert`, `Delete`, and `IsThere`. We replace the relational operators with the `ComparedTo` function from the `Entry` class, thereby specializing the list. But we can directly use the operations that do not require a comparison.

Is there some way that we could avoid this specialization and have a linked list that works for many different types? Yes—several advanced features of C++ will allow us to solve this problem by creating a general list. We look at one of them in Chapter 16.

Do we really need to change `Delete`? Our problem doesn't indicate that we need to delete an appointment, but we should anticipate such an operation in the future. Note that "item" is of class `Entry`, and our comparisons are based on time, so `ComparedTo` in class `Entry` just calls `ComparedTo` in class `TimeOfDay`. `IsThere` should also be changed because the client needs to be sure the item isn't in the list before inserting it.

```
Insert(In item)
...
WHILE currPtr != NULL AND
currPtr->component.ComparedTo(item) == BEFORE
...
```