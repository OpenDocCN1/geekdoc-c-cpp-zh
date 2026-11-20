| Function | Description |
| :--- | :--- |
| end() | This function is used to return an iterator reference to the last element of a list container. Following is its general declaration:<br>`iterator end();` |
| remove() | This function is used to delete a given element of a list container. It deletes all the occurrences of an element we want to delete from a list container. Following is its general declaration:<br>`remove(element);`<br><br>The argument `element` specifies the actual element we want to delete from a list container. The program # 12 demonstrates this function in details. |
| reverse() | This function is used to reverse the entire elements of a list container. Following is its general declaration:<br>`void reverse();` |
| merge() | This function is used to combine the two sorted lists containers. The program # 10 demonstrates this function in details. |

# Program # 7

Write a program that inserts elements to the rear end of a list container and displays them on the screen.

# Program

```
#include<iostream>
#include<conio.h>
#include<list>
using namespace std;
int main()
{
 list <int> lst; //Declare a list lst
 list <int> :: iterator it; //Declare an iterator variable for the list lst
 int limit, element, i;
```