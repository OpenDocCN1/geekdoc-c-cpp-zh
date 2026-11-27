Programs that use the deque ADT must include the deque header. Because we are concentrating on its queue-like characteristics, we will focus our attention on the push_back, pop_front, and front member functions. Table 18-4 describes them.

| Member Function | Examples and Description |
| :--- | :--- |
| push_back | iDeque.push_back(); Accepts as an argument a value to be inserted into the deque. The argument is inserted after the last element. (Pushed onto the back of the deque.) |
| pop_front | iDeque.pop_front(); Removes the first element of the deque. |
| front | cout << iDeque.front() << endl; front returns a reference to the first element of the deque. |

Program 18-11 demonstrates the deque container.

```
```cpp
// This program demonstrates the STL deque container.
#include <iostream>
#include <deque>
using namespace std;

int main()
{
   const int MAX = 8; // Max value
   int count; // Loop counter

   // Create a deque object.
   deque<int> iDeque;

   // Enqueue a series of numbers.
   cout << "I will now enqueue items...\n";
   for (count = 2; count < MAX; count += 2)
   {
      cout << "Pushing " << count << endl;
      iDeque.push_back(count);
   }

   // Dequeue and display the numbers.
   cout << "I will now dequeue items...\n";
   for (count = 2; count < MAX; count += 2)
   {
      cout << "Popping " << iDeque.front() << endl;
      iDeque.pop_front();
   }
   return 0;
}
```
```