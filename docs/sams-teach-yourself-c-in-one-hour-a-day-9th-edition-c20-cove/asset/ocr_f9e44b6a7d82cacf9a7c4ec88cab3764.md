# Output

```
Sorting in alphabetical order via operator<:
Angelina Jolie: +1 745 641 314
Angi Merkel: +49 23456 5466
Bill Gates: +1 97 7897 8799 8
John Travolta: 91 234 4564 789
Oprah Winfrey: +1 7889 879 879
Vlad Putin: +7 6645 4564 797
```

```
Sorting in order of phone numbers via predicate:
Angelina Jolie: +1 745 641 314
Oprah Winfrey: +1 7889 879 879
Bill Gates: +1 97 7897 8799 8
Angi Merkel: +49 23456 5466
Vlad Putin: +7 6645 4564 797
John Travolta: 91 234 4564 789
```

```
After erasing Putin from the list:
Angelina Jolie: +1 745 641 314
Oprah Winfrey: +1 7889 879 879
Bill Gates: +1 97 7897 8799 8
Angi Merkel: +49 23456 5466
John Travolta: 91 234 4564 789
```

# Analysis

For a start, focus on main() in Lines 54 through 80. Line 56 instantiates a list of address book items of type ContactItem. Lines 57 through 62 populate this list with names and (fake) telephone numbers of celebrities; Line 56 displays this initial order. Line 67 uses list::sort() without a predicate function. In the absence of a predicate, this sort function seeks the presence of the operator <= in ContactItem, which is defined in Lines 36 through 39. ContactItem::operators helps list::sort() sort its elements in alphabetical order of the stored names (and not based on telephone numbers or using a random logic). To sort the same list based on the phone numbers, you use list::sort() and supply the binary predicate function SortOnPhoneNumber() as an argument in Line 71. This function, implemented in Lines 48 through 52, ensures that the input arguments of type ContactItem are compared to each other on the basis of the phone numbers and not the names. Thus, it helps list::sort() sort the list of celebrities on the basis of their phone numbers, as the output indicates. Finally, Line 76 uses list::remove() to remove a celebrity contact from the list. You supply an object with the celebrity's name as a parameter; list::remove() compares this object to other elements in the list, using ContactItem::operators==, which is implemented in Lines 30 through 33. This operator returns true if the names match, helping list::remove() decide what the criteria for a match should be.

This example demonstrates how STL's template version of a linked list can be used to create a list of any object type, and it also shows the importance of operators and predicates.