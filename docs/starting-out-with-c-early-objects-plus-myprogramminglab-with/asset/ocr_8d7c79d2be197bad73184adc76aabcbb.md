elements of the donations array, and the elements of the arrPtr array are set to point to the elements of the donations array.

# The selectSort Member Function

The selectSort function is a modified version of the selection sort algorithm. The only difference is that this function sorts an array of pointers. Instead of sorting on the contents of the array's elements, the array is sorted on the contents of what its elements point to. Here is the pseudocode.

```
For scan is set to the values 0 up to (but not including) the next-
to-last subscript in arrPtr
Set minIndex variable to scan
Set minElem pointer to arrPtr[scan]
For index variable is set to the values from (scan + 1) through
the next-to-last subscript in arrPtr
If *(arrPtr[index]) is less than *minElem
Set minElem to arrPtr[index]
Set minIndex to index
End If
End For
Set arrPtr[minIndex] to arrPtr[scan]
Set arrPtr[scan] to minElem
End For
```

Here is the C++ code for the function:

```
void DonationList::selectSort()
{
   int minIndex;
   double *minElem;

   for (int scan = 0; scan < (numDonations - 1); scan++)
   {
      minIndex = scan;
      minElem = arrPtr[scan];
      for(int index = scan + 1; index < numDonations; index++)
      {
         if (*(arrPtr[index]) < *minElem)
         {
            minElem = arrPtr[index];
            minIndex = index;
         }
      }
      arrPtr[minIndex] = arrPtr[scan];
      arrPtr[scan] = minElem;
   }
}
```

# The show Member Function

The show member function simply displays the contents of the donations array sequentially. Here is its pseudocode: