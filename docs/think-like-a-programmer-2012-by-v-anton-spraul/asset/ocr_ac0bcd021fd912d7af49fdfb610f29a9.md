As quirky as that is, though, it could actually have been much worse.
What if the last line of the code had removed the first record, the “Elsie”
node? In that case, the _listHead inside s2 would have been updated to point
to “John”, and the “Elsie” node would have been deleted. The _listHead inside
s1, however, would still point to the deleted “Elsie” node, a dangerous dang-
gling reference, as shown in Figure 5-5.

![](bbox=[0.25, 0.19, 0.85, 0.36])

The solution to this issue is a deep copy, which means we don’t just copy
the pointer to the structure but rather make copies of everything in the struc-
ture. In this case, it means copying all of the nodes in the list to make a true
list copy. As before, let’s start by making a private helper method, in this case,
one that copies a studentlist. The declaration in the class’s private section
looks like this:

```
studentlist copylist(const studentlist original);
```

As before, I’ve chosen a noun for a method that returns a value. The
implementation for the method is as follows:

```
● studentCollection::studentlist studentCollection::copylist(const studentlist original) {
  ○ if (original == NULL) {
    return NULL;
    }
  studentlist newList = new studentNode;
  ○ newList->studentData = original->studentData;
  ○ studentNode * oldLoopPtr = original->next;
  ○ studentNode * newLoopPtr = newList;
  while (oldLoopPtr != NULL) {
    ○ newLoopPtr->next = new studentNode;
    newLoopPtr = newLoopPtr->next;
    newLoopPtr->studentData = oldLoopPtr->studentData;
    oldLoopPtr = oldLoopPtr->next;
    }
  ○ newLoopPtr->next = NULL;
  } return newList;
}
```