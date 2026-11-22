```
}
cout<<setw(0);
cout<<endl;
}

void display(int row, int col, int a[10][10])
{
for(int i=0;i<row;i++)
{
for(int j=0;j<col;j++)
{
cout<<a[i][j]<<setw(5);
cout<<setw(0);
cout<<endl;
}
}

void main()
{
int i, j, x[10][10];
int row, col;
cout<<"Enter row of Matrix x ";
cin>>row;
cout<<"Enter col of Matrix x ";
cin>>col;
cout<<endl;
cout<<"Enter element of matrix x now"<<endl;
for(i=0;i<row;i++)
{
for(j=0;j<col;j++)
{
cout<<"Enter element of x["<<i<<"]["<<j<<"]:";
cin>>x[i][j];
}
}
cout<<"Element of matrix x is:"<<endl;
display(row, col, x);
cout<<"Transpose of matrix x is:"<<endl;
transpose(row, col, x);
}
```

# Q22. Write a program to sort the elements of an array.

Ans.

```
#include <iostream.h>

void display(int array[], int n)
{
int i;
for(i=0;i<n;i++)
{
cout<<array[i]<<endl;
}
}

void sort(int array[], int n)
{
int temp = 0;
```