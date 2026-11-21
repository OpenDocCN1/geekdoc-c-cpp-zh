# # DISPLAY 9.4 Arrays and Pointer Variables

```
1 //Program to demonstrate that an array variable is a kind of pointer variable.
2 #include <iostream>
3 using namespace std;
4 
5 typedef int* IntPtr;
6 
7 int main( )
8 {
9    IntPtr p;
10   int a[10];
11   int index;
12 
13   for (index = 0; index < 10; index++)
14      a[index] = index;
15 
16   p = a;
17 
18   for (index = 0; index < 10; index++)
19      cout << p[index] << " ";
20   cout << endl;
21 
22   for (index = 0; index < 10; index++)
23      p[index] = p[index] + 1;
24 
25   for (index = 0; index < 10; index++)
26      cout << a[index] << " ";
27   cout << endl;
28 
29   return 0;
30 }
```

# ## Output

```
0 1 2 3 4 5 6 7 8 9
1 2 3 4 5 6 7 8 9 10
```

# ## Creating and Using Dynamic Arrays

One problem with the kinds of arrays you have used thus far is that you must specify the size of the array when you write the program—but you may not know what size array you need until the program is run. For example, an array might hold a list of student identification numbers, but the size of the class may be different each time the program is run. With the kinds of arrays you have used thus far, you must estimate the largest possible size you may need