+   • Member functions of the list class are summarized in Table 23.3.

# Table 23.3 List Class Member Functions

| Function name | Purpose |
| :--- | :--- |
| Begin() | Gives reference to the first element |
| Back() | Gives reference to the last element |
| Clear() | Removes all elements of the list |
| Empty() | Checks whether the list is empty or not |
| End() | Gives reference to the end of the list |
| Erase() | Deletes the element as specified |
| Insert() | Inserts the element as specified |
| Merge() | Merges two ordered lists |
| Pop_back() | Deletes the last element |
| Pop_front() | Deletes the first element |
| Remove() | Deletes the element as specified |
| Resize() | Alters the sizes of the list |
| Reverse() | Reverse the list |
| Size() | Gives the size of the list |
| Sort() | Sorts the list |
| Splice() | Inserts a list into the invoking list |
| Swap() | Interchanges the elements of the list with the invoking list |
| Unique() | Deletes the duplicating element from the list |

# Program 23.2 Illustrate the Usage of List

```
#include<iostream.h>
#include<list>
Using namespace std;
int main(void)
{
 list<int> L1;
 list<int> L2(10);
 for(i=0; i<5; i++)
 {
 cout<<"Enter an element"
 cin>>>x;
 L1.push_back(x);
}
```