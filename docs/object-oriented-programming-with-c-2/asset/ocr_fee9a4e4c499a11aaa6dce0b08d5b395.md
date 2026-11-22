# EXAMPLE

To display the elements of a three-dimensional array a, the function looks as follows:

```
void display(int a [] [10] [10], int t, int r, int c)
{
    local variables
    statements
}
```

The sizes specified within the second and the third pair of square brackets should be same as those of the actual array to be passed. While calling the function, the calling program needs to pass just the array name (with no square brackets), no. of tables , no. of rows and no. of columns as:

```
display(b, t, r, c)
```

where b is a two-dimensional array declared in the calling program, t, r and c provide the number of tables, the no. of rows and no. of columns of the array respectively.

| Program 8.20 To Illustrate Passing Three-dimensional Arrays to Functions as Arguments |

```
#include <iostream.h>
#include <iomanip.h>
void display(int a [] [2] [2], int t, int r, int c);
int main(void)
{
    int a[2][2][2] = { 1, 2, 3, 4, 5, 6, 7, 8};
    display(a, 2, 2, 2);
    return 0;
}
void display(int a [] [2] [2], int t, int r, int c)
{
    int i, j, k;
    for(i = 0;i < t; i++)
    {
        cout << "Table - " << i+1 << "\n";
        for(j = 0; j < r; j++)
        {
            for(k = 0; k < c; k++)
            {
                cout << setw(4) << a[i][j][k];
            }
            cout << "\n";
        }
        cout << "\n";
    }
}
```