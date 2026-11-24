that the list must contain a variable that indicates where in the list the next item is to be found in an iteration. Because we are working with arrays, we assume that this variable will be an integer index. Let's call it currentPos.

In FIGURE 13.3, you can see that the array goes from data[0] through data[MAX_LENGTH-1], but the list elements stored in the array go from data[0] through data[length-1]. The number of places in the array is fixed, but the number of values in the list that is stored there may vary.

We can use a C++ class named List to represent the List ADT in our programs. For the concrete data representation, we use three items: a one-dimensional array to hold the list items, an int variable that stores the current length of the list, and an int variable that is used for iteration. When we compile the List class, we need to supply definitions for MAX_LENGTH and ItemType, the type of the items in the list.

```
const int MAX_LENGTH = [blue box] // Maximum possible number of
typedef [blue box] ItemType; // Type of each component
// components needed
// (a simple type or the
// string class)
```

Here is the complete specification for the class List that implements the ADT List. For this implementation, we use a MAX_LENGTH of 100 and an ItemType of string.

![](bbox=[0.322, 0.556, 0.677, 0.803])

FIGURE 13.3 The Structure of the List Class