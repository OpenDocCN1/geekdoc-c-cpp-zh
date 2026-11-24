+   10. Add a constructor to the **MatrixNotCompatibleException** class. The constructor should take two **Matrix** objects and a **string** object as parameters. The constructor should use the **string** object to call the **base** constructor and instantiate the **matrix1** and **matrix2** fields by using the **Matrix** parameters.

+   11. Build the solution and correct any errors. At the end of the exercise, your code should resemble the following code example.

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Runtime.Serialization;

namespace MatrixOperators
{
    public class Matrix
    {
        int[,] data;

        public Matrix(int Size)
        {
            data = new int[Size, Size];
        }

        public int this[int RowIndex, int ColumnIndex]
        {
            get
            {
                if (RowIndex > data.GetUpperBound(0) ||
                    ColumnIndex > data.GetUpperBound(0))
                {
                    throw new IndexOutOfRangeException();
                }
                else
                {
                    return data[RowIndex, ColumnIndex];
                }
            }
            set
            {
                if (RowIndex > data.GetUpperBound(0) ||
                    ColumnIndex > data.GetUpperBound(0))
                {
                    throw new IndexOutOfRangeException();
                }
                else
```