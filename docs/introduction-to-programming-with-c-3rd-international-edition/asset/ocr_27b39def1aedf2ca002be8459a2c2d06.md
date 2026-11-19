The program is given in Listing 7.7.

# LISTING 7.7 ReverseArray.cpp

```
1 #include <iostream>
2 using namespace std;
3
4 // reverseList is the reversal of list
5 void reverse(const int list[], int newlist[], int size)
6 {
7     for (int i = 0, j = size - 1; i < size; i++, j--)
8     {
9         newlist[j] = list[i];
10     }
11 }
12
13 void printArray(const int list[], int size)
14 {
15     for (int i = 0; i < size; i++)
16         cout << list[i] << " ";
17 }
18
19 int main()
20 {
21     const int SIZE = 6;
22     int list[] = {1, 2, 3, 4, 5, 6};
23     int newlist[SIZE];
24
25     reverse(list, newList, SIZE);
26
27     cout << "The original array: ";
28     printArray(list, SIZE);
29     cout << endl;
30
31     cout << "The reversed array: ";
32     printArray(newlist, SIZE);
33     cout << endl;
34
35     return 0;
36 }
```

The original array: 1 2 3 4 5 6
The reversed array: 6 5 4 3 2 1

The reverse function (lines 5–11) uses a loop to copy the first element, second, ..., and so on in the original array to the last element, second last, ..., in the new array, as shown in the following diagram:

![](bbox=[0.45, 0.83, 0.72, 0.89])