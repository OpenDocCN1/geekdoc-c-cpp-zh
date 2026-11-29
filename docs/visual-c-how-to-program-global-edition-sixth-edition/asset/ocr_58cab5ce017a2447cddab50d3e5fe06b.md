The algorithm continues by comparing 10 to 30, with 10 becoming the third element in the array, and so on.

# Implementing Merge Sort

Lines 29–32 of Fig. 18.6 declare the MergeSort method. Line 31 calls private method SortArray with 0 and data.Length - 1 as the arguments—these are the beginning and ending indices of the array to be sorted. These values tell SortArray to operate on the entire array. Method Subarray (lines 116–127)—which is called from methods SortArray (35–56) and Merge (59–113)—produces a string representation of a portion of the array. The program displays these strings to help visualize the sort algorithm—the output shows the splits and merges performed by MergeSort as the algorithm progresses.

```
// Fig. 18.6: MergeSortTest.cs
// Class that creates an array filled with random integers.
// Provides a method to sort the array with merge sort.
using System;

public class MergeSortTest
{
   static void Main()
   {
      var generator = new Random();
      var data = new int[10]; // create space for array

      // fill array with random ints in range 10-99
      for (var i = 0; i < data.Length; ++i)
      {
         data[i] = generator.Next(10, 100);
      }

      Console.WriteLine("Unsorted array:");
      Console.WriteLine(string.Join(" ", data) + "\n"); // display array

      MergeSort(data); // sort array

      Console.WriteLine("Sorted array:");
      Console.WriteLine(string.Join(" ", data) + "\n"); // display array
   }

   // calls recursive SortArray method to begin merge sorting
   public static void MergeSort(int[] values)
   {
      SortArray(values, 0, values.Length - 1); // sort entire array
   }

   // splits array, sorts subarrays and merges subarrays into sorted array
   private static void SortArray(int[] values, int low, int high)
   {
```

Fig. 18.6 Class that creates an array filled with random integers. Provides a method to sort the array with merge sort. (Part 1 of 5.)