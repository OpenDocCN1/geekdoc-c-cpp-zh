# DISPLAY 14.5 Pseudocode for Binary Search

```
int a[Some_Size_Value];
```

Algorithm to search a[first] through a[last]

```
1  //Precondition:
2  //a[first]<= a[first + 1] <= a[first + 2] <... < a[last]
```

To Locate the value key:

```
1  if (first > last) //A stopping case
2      found = false;
3  else
4  {
5      mid = approximate midpoint between first and last;
6      if (key == a[mid]) //A stopping case
7      {
8          found = true;
9          location = mid;
10     }
11     else if key < a[mid] //A case with recursion
12         search a[first] through a[mid - 1];
13     else if key > a[mid] //A case with recursion
14         search a[mid + 1] through a[last];
15 }
```

# DISPLAY 14.6 Recursive Function for Binary Search (part 1 of 2)

```
1  //Program to demonstrate the recursive function for binary search.
2  #include <iostream>
3  using namespace std;
4  const int ARRAY_SIZE = 10;
5
6
7  void search(const int a[], int first, int last,
8      int key, bool& found, int& location);
9  //Precondition: a[first] through a[last] are sorted in increasing order.
10 //Postcondition: if key is not one of the values a[first] through a[last],
11 //then found == false; otherwise, a[location] == key and found == true.
12
13
14 int main( )
15 {
16     int a[ARRAY_SIZE];
17     const int final_index = ARRAY_SIZE - 1;
18
```