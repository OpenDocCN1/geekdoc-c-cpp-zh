| swap() | This function is used to swap the elements of the deque container. |
| clear() | This function is used to remove all the elements of a deque container. Following is its general declaration:
void clear(); |

# Program # 20

Write a program that inserts elements in a deque container using both the ends of a deque container and displays them on the screen.

# Program

```
#include <iostream>
#include<conio.h>
#include <deque>
using namespace std;
int main()
{
deque<char> dq; //Declare a deque for character elements
deque<char> :: iterator it; //Declare an iterator variable
dq.push_front('A');
dq.push_front('B');
dq.push_front('C');
dq.push_back('B');
dq.push_back('A');
for (it = dq.begin(); it != dq.end(); it++)
cout <<*it<<" ";
return 0;
}
```

Following would be the output of this program:

C B A B A