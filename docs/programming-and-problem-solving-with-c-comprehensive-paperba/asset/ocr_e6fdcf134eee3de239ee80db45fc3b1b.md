```
void List::ResetList()
{
   currentPos = 0;
}
bool List::HasNext() const
{
   return (currentPos != length);
}
ItemType List::GetNextItem()
{
   ItemType item;
   item = data[currentPos];
   currentPos++;
   return item;
}
```

Reset and GetNextItem are designed to be used in a loop in the client program that iterates through all the items in the list. The precondition in the specifications for GetNextItem protects against trying to access an array element that is not in the list. Look back at the Temperature program. HasNext and GetNextItem were used once to print the original list; ResetList, HasNext, and GetNextItem were used once to print the corrected list.

# SOFTWARE MAINTENANCE CASE STUDY: Enhancing Class List with a Sort

Although we are implementing an unsorted list ADT, sometimes the user of the List class may want to rearrange the list components into a certain order just before printing the list. For example, the user might want to put a list of stock numbers into either ascending or descending order, or the user might want to put a list of words into alphabetical order. In software development, arranging list items into order is a very common operation and is known as sorting.

If you were given a sheet of paper with a column of 20 numbers on it and were asked to write the numbers in ascending order, you would probably do the following:

+   1. Make a pass through the list, looking for the smallest number.
+   2. Write it on the paper in a second column.
+   3. Cross the number off the original list.
+   4. Repeat the process, always looking for the smallest number remaining in the original list.
+   5. Stop when all the numbers have been crossed off.

We can implement this algorithm directly in C++, but we need two arrays—one for the original list and a second for the sorted list. If the list is large, we might not have enough memory for two copies of it. Also, how do we "cross off" an array component? We could simulate crossing off a value by replacing it with some dummy value like INT_MAX. That is, we would set the value of the crossed-off value to something that would not interfere with the processing of the rest of the components. However, a slight variation of our hand-done algorithm allows us to sort

> Sorting - Arranging the components of a list into order (for instance, words into alphabetical order or numbers into ascending or descending order)