And the following set of nested loops displays all the elements of the `values` array in a ListBox control named `outputListBox`:

```
// Display the array contents.
For (int row = 0; row < ROWS; row++)
{
    for (int col = 0; col < COLS; col++)
    {
        outputListBox.Items.Add(values[row, col].ToString());
    }
}
```

# Implicit Sizing and Initialization of Two-Dimensional Arrays

As with a one-dimensional array, you may provide an initialization list for a two-dimensional array. Recall that when you provide an initialization list for an array, you cannot provide the upper subscript numbers. When initializing a two-dimensional array, you must provide the comma to indicate the number of dimensions. The following is an example of a two-dimensional array declaration with an initialization list:

```
int[,] values = { { 1, 2, 3 },
{4, 5, 6 },
{7, 8, 9} };
```

Initialization values for each row are enclosed in their own set of braces. In this example, the initialization values for row 0 are {1, 2, 3}, the initialization values for row 1 are {4, 5, 6}, and the initialization values for row 2 are {7, 8, 9}. So, this statement declares an array with three rows and three columns. The values are assigned to the `values` array in the following manner:

+   - values[0, 0] is set to 1.
+   - values[0, 1] is set to 2.
+   - values[0, 2] is set to 3.
+   - values[1, 0] is set to 4.
+   - values[1, 1] is set to 5.
+   - values[1, 2] is set to 6.
+   - values[2, 0] is set to 7.
+   - values[2, 1] is set to 8.
+   - values[2, 2] is set to 9.

Tutorial 7-3 gives you hands-on practice working with a two-dimensional array.

![](bbox=[0.15, 0.8, 0.22, 0.91])

# Tutorial 7-3:
Completing the Seating Chart Application

In this tutorial, you complete the Seating Chart application. The application's form, which is shown in Figure 7-40, uses a PictureBox control to display an airplane seating chart that is arranged in rows and columns. When completed, the application allows the user to enter valid row and column numbers in the rowTextBox and colTextBox text boxes and then click the Display Price button. The price of the selected seat will be displayed in the priceLabel control. The following table shows the seat prices: