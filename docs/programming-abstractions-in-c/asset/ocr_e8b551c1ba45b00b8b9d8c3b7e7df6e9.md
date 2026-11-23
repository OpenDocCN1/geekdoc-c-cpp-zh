Your mission is to write a function `sort(vec)` that rearranges the elements into ascending order, like this:

| 19 | 25 | 30 | 37 | 56 | 58 | 73 | 95 |
|---|---|---|---|---|---|---|---|
| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |

# The selection sort algorithm

There are many algorithms you could choose to sort a vector of integers into ascending order. One of the simplest is called _selection sort_. Given a vector of size _N_, the selection sort algorithm goes through each element position and finds the value that should occupy that position in the sorted vector. When it finds the appropriate element, the algorithm exchanges it with the value that previously occupied the desired position to ensure that no elements are lost. Thus, on the first cycle, the algorithm finds the smallest element and swaps it with the first vector position. On the second cycle, it finds the smallest remaining element and swaps it with the second position. Thereafter, the algorithm continues this strategy until all positions in the vector are correctly ordered. An implementation of `sort` that uses selection sort is shown in Figure 10-1.

# FIGURE 10-1 Implementation of the selection sort algorithm

```
/*
 * Function: sort
 * --------------------
 * This implementation uses an algorithm called selection sort, which can
 * be described as follows. With your left hand (lh), point at each element
 * in the vector in turn, starting at index 0. At each step in the cycle:
 *
 * 1. Find the smallest element in the range between your left hand and the
 *    end of the vector, and point at that element with your right hand (rh).
 *
 * 2. Move that element into its correct position by exchanging the elements
 *    indicated by your left and right hands.
 *
 */

void sort(Vector<int>& vec) {
  int n = vec.size();
  for (int lh = 0; lh < n; lh++) {
    int rh = lh;
    for (int i = lh + 1; i < n; i++) {
      if (vec[i] < vec[rh]) rh = i;
    }
    int tmp = vec[lh];
    vec[lh] = vec[rh];
    vec[rh] = tmp;
  }
}
```