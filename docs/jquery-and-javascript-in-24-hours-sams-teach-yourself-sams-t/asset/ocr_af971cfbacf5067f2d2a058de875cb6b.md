The problem here is that x and y are being passed to swap() by value. Local copies were made in the function and those copies were swapped, but the originals remained unchanged. What you want to do is pass x and y by reference.

There are two ways to solve this problem in C++: You can make the parameters of swap() pointers to the original values or you can pass in references to the original values.

# Making swap() Work with Pointers

When you pass in a pointer, you pass in the actual address of the object. Thus, the function can manipulate the value at that address.

To make swap() change the actual values using pointers, the function should be declared to accept two int pointers. Then, by dereferencing the pointers, the values of x and y will, in fact, be swapped. The PointerSwap program in Listing 12.5 demonstrates this idea.

# LISTING 12.5 The Full Text of PointerSwap.cpp

```
1: #include <iostream>
2:
3: void swap(int *x, int *y);
4:
5: int main()
6: {
7:    int x = 5, y = 10;
8:
9:    std::cout << "Main. Before swap, x: " << x
10:       << " y: " << y << std::endl;
11:
12:    swap(&x, &y);
13:
14:    std::cout << "Main. After swap, x: " << x
15:       << " y: " << y << std::endl;
16:
17:    return 0;
18: }
19:
20: void swap(int *px, int *py)
21: {
22:    int temp;
23:
24:    std::cout << "Swap. Before swap, *px: " << *px
25:       << " *py: " << *py << std::endl;
26:
27:    temp = *px;
28:    *px = *py;
29:    *py = temp;
30:
31:    std::cout << "Swap. After swap, *px: " << *px
32:       << " *py: " << *py << std::endl;
33: }
```