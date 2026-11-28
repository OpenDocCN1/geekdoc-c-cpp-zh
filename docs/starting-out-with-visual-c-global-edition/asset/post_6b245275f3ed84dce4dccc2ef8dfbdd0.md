
## Figure 7-31 Values in the array after the second swap

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_456_0.png)

Once again, the process is repeated, but this time the scan begins at element 2. The algorithm will find that element 5 contains the next smallest value. This element's value is swapped with that of element 2, causing the array to appear as shown in Figure 7-32.

## Figure 7-32 Values in the array after the third swap

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_456_1.png)

Next, the scanning begins at element 3. Its value is swapped with that of element 5, causing the array to appear as shown in Figure 7-33.

## Figure 7-33 Values in the array after the fourth swap

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_456_2.png)

At this point, there are only two elements left to sort. The algorithm finds that the value in element 5 is smaller than that of element 4, so the two are swapped. This puts the array in its final arrangement, as shown in Figure 7-34.

## Figure 7-34 Values in the array after the fifth swap

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_456_3.png)

## Swapping Array Elements

As you saw in the description of the selection sort algorithm, certain elements are swapped as the algorithm steps through the array. Let's briefly discuss the process of swapping two items in computer memory. Assume we have the following variable declarations:

```
int a = 1;
int b = 9;
```

Suppose we want to swap the values in these variables so the variable a contains 9 and the variable b contains 1. At first, you might think that we need only assign the variables to each other, like this:

```
// ERROR! The following does NOT swap the variables.
a = b;
b = a;
```

To understand why this does not work, let's step through the code. The first statement is a = b. This causes the value 9 to be assigned to a. But, what happens to the value 1 that was previously stored in a? Remember, when you assign a new value to a variable, the new value replaces any value that was previously stored in the variable. So, the old value, 1, is thrown away. Then the next statement is b = a. Since the variable a contains 9, this assigns 9 to b. After these statements execute, the variables a and b both contain the value 9.

To successfully swap the contents of two variables, we need a third variable that can serve as a temporary storage location:

```
int temp;
```

Then we can perform the following steps to swap the values in the variables a and b:

- Assign the value of a to temp.
- Assign the value of b to a.
- Assign the value of temp to b.

Figure 7-35 shows the contents of these variables as we perform each of these steps. Notice that after the steps are finished, the values in a and b are swapped.

## Figure 7-35 Swapping the values of a and b

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_457_0.png)

Here is the code for a Swap method that we can use to swap two int values:

```
1 private void Swap(ref int a, ref int b)
2 {
3 int temp = a;
4 a = b;
5 b = temp;
6 }
```

> NOTE: It is critical that we use reference parameters in the Swap method because the method must be able to change the values of the items that are passed to it as arguments.

Let's look at a complete program that demonstrates the Selection Sort algorithm. In the Chap07 folder of the Student Sample Programs, you will find a project named Selection Sort. Figure 7-36 shows the application's form. On the left, you see the form in the Designer, with the names of various controls. On the right, you see the form at run time, after the Go button has been clicked. When you click the Go button, the following actions take place:

- An int array is created, initialized with unsorted values.
- The contents of the array are displayed in the originalListBox control.
- The array is passed as an argument to the SelectionSort method. The method uses the Selection Sort algorithm to sort the array.
- The contents of the array are displayed in the sortedListBox control.

Program 7-3 shows the complete code for the Selection Sort application.

## Figure 7-36 The Selection Sort application's form

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_458_0.png)

## Program 7-3 Complete code for Form1 in the Selection Sort application

```
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace Selection_Sort
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }
    }
// The SelectionSort method accepts an int array as an argument.
// It uses the Selection Sort algorithm to sort the array.
private void SelectionSort(int[] iArray)
{
    int minIndex; // Subscript of smallest value in scanned area
    int minValue; // Smallest value in the scanned area

    // The outer loop steps through all the array elements,
    // except the last one. The startScan variable marks the
    // position where the scan can begin.
    for (int startScan = 0; startScan < iArray.Length - 1; startScan++)
    {
        // Assume the first element in the scannable area
        // is the smallest value.
        minIndex = startScan;
        minValue = iArray[startScan];

        // Scan the array, starting at the 2nd element in the
        // scannable area, looking for the smallest value.
        for (int index = startScan + 1; index < iArray.Length; index++)
        {
            if (iArray[index] < minValue)
            {
            minValue = iArray[index];
            minIndex = index;
            }
        }

        // Swap the element with the smallest value with the
        // first element in the scannable area.
        Swap(ref iArray[minIndex], ref iArray[startScan]);
    }
}

// The Swap method accepts two integer arguments, by reference,
// and swaps their contents.
private void Swap(ref int a, ref int b)
{
    int temp = a;
    a = b;
    b = temp;
}

private void goButton_Click(object sender, EventArgs e)
{
    // Create an array of integers.
    int[] numbers = { 4, 6, 1, 3, 5, 2 };

    // Display the array in original order.
    foreach (int value in numbers)
    {
        originalListBox.Items.Add(value);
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

## The Binary Search Algorithm

Previously in this chapter, we discussed the sequential search algorithm, which uses a loop to step sequentially through an array, starting with the first element. It compares each element with the value being searched for, and stops when the value is found or the end of the array is encountered. If the value being searched for is not in the array, the algorithm unsuccessfully searches to the end of the array.

The advantage of the sequential search is its simplicity: It is very easy to understand and implement. Furthermore, it does not require the data in the array to be stored in any particular order. Its disadvantage, however, is its inefficiency. If the array being searched contains 20,000 elements, the algorithm has to look at all 20,000 elements in order to find a value stored in the last element.

In an average case, an item is just as likely to be found near the beginning of an array as near the end. Typically, for an array of n items, the sequential search locates an item in n/2 attempts. If an array has 50,000 elements, the sequential search makes a comparison with 25,000 of them in a typical case. This is assuming, of course, that the search item is consistently found in the array. (n/2 is the average number of comparisons. The maximum number of comparisons is always n.)

When the sequential search fails to locate an item, it must make a comparison with every element in the array. As the number of failed search attempts increases, so does the average number of comparisons. Although the sequential search algorithm is adequate for small arrays, it should not be used on large arrays if speed is important.

The binary search is a clever algorithm that is much more efficient than the sequential search. Its only requirement is that the values in the array must be sorted in ascending order. Instead of testing the array's first element, this algorithm starts with the element in the middle. If that element happens to contain the desired value, then the search is over. Otherwise, if the value in the middle element is either greater than or less than the value being searched for. If it is greater, then the desired value (if it is in the list) will be found somewhere in the first half of the array. If it is less, then the desired value (again, if it is in the list) will be found somewhere in the last half of the array. In either case, half of the array's elements have been eliminated from further searching.

If the desired value has not been found in the middle element, the procedure is repeated for the half of the array that potentially contains the value. For instance, if the last half of the array is to be searched, the algorithm tests its middle element. If the desired value is not
