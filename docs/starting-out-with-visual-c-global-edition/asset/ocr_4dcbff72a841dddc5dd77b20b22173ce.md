```
72      }
73
74      // Sort the array.
75      SelectionSort(numbers);
76
77      // Display the array in sorted order.
78      foreach (int value in numbers)
79      {
80          sortedListBox.Items.Add(value);
81      }
82  }
83
84  private void exitButton_Click(object sender, EventArgs e)
85  {
86      // Close the form.
87      this.Close();
88  }
89
90 }
```

# **The Binary Search Algorithm**

Previously in this chapter, we discussed the sequential search algorithm, which uses a loop to step sequentially through an array, starting with the first element. It compares each element with the value being searched for, and stops when the value is found or the end of the array is encountered. If the value being searched for is not in the array, the algorithm unsuccessfully searches to the end of the array.

The advantage of the sequential search is its simplicity: It is very easy to understand and implement. Furthermore, it does not require the data in the array to be stored in any particular order. Its disadvantage, however, is its inefficiency. If the array being searched contains 20,000 elements, the algorithm has to look at all 20,000 elements in order to find a value stored in the last element.

In an average case, an item is just as likely to be found near the beginning of an array as near the end. Typically, for an array of n items, the sequential search locates an item in n/2 attempts. If an array has 50,000 elements, the sequential search makes a comparison with 25,000 of them in a typical case. This is assuming, of course, that the search item is consistently found in the array. (n/2 is the average number of comparisons. The maximum number of comparisons is always n.)

When the sequential search fails to locate an item, it must make a comparison with every element in the array. As the number of failed search attempts increases, so does the average number of comparisons. Although the sequential search algorithm is adequate for small arrays, it should not be used on large arrays if speed is important.

The binary search is a clever algorithm that is much more efficient than the sequential search. Its only requirement is that the values in the array must be sorted in ascending order. Instead of testing the array's first element, this algorithm starts with the element in the middle. If that element happens to contain the desired value, then the search is over. Otherwise, if the value in the middle element is either greater than or less than the value being searched for. If it is greater, then the desired value (if it is in the list) will be found somewhere in the first half of the array. If it is less, then the desired value (again, if it is in the list) will be found somewhere in the last half of the array. In either case, half of the array's elements have been eliminated from further searching.

If the desired value has not been found in the middle element, the procedure is repeated for the half of the array that potentially contains the value. For instance, if the last half of the array is to be searched, the algorithm tests its middle element. If the desired value is not