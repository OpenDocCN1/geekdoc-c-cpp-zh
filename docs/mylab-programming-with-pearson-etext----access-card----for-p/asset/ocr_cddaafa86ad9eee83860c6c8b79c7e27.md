# DISPLAY 7.12 Sorting an Array (part 2 of 2)

```
//Place the correct value in a[index]:
index_of_next_smallest =
   index_of_smallest(a, index, number_used);
swap_values(a[index], a[index_of_next_smallest]);
//a[0] <= a[1] <= ...<= a[index] are the smallest of the original array
//elements. The rest of the elements are in the remaining positions.
}
}
```

```
void swap_values(int& v1, int& v2)
{
   int temp;
   temp = v1;
   v1 = v2;
   v2 = temp;
}
```

```
int index_of_smallest(const int a[], int start_index, int number_used)
{
   int min = a[start_index],
       index_of_min = start_index;
   for (int index = start_index + 1; index < number_used; index++)
      if (a[index] < min)
      {
         min = a[index];
         index_of_min = index;
      } //min is the smallest of a[start_index] through a[index]
   return index_of_min;
}
```

# Sample Dialogue

This program sorts numbers from lowest to highest.
Enter up to 10 nonnegative whole numbers.
Mark the end of the list with a negative number.
80 30 50 70 60 90 20 30 40 -1
In sorted order the numbers are:
20 30 30 40 50 60 70 80 90