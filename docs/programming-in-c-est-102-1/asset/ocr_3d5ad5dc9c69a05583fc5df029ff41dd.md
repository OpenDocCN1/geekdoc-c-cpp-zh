```
displaymatrix(a,row,col);
//Display B matrix
printf("\nDisplaying B matrix....\n");
displaymatrix(b,row,col);
//Displaying sum of two matrices
printf("\nDisplaying the sum of A and B matrices ....\n");
addmatrix(a,b,row,col);
//Displaying product of two matrices
printf("\nDisplaying the product of A and B matrices ....\n");
multiplymatrix(a,b,row,col,val) ;
//Displaying transpose of A matrix
printf("\nDisplaying transpose of A matrix. ....\n");
transposematrix(a,row,col);
//Displaying transpose of B matrix
printf("\nDisplaying transpose of B matrix.....\n");
transposematrix(b,row,col);
printf("\n");
return 0;
}
//Function to read the matrix value
void readmatrix(int read[10][10],int row,int col)
{
int i,j;
for(i=0;i<row;i++)
{
for(j=0;j<col;j++)
{
scanf("%d",&read[i][j]);
}
}
}
//Function to display the matrix value
void displaymatrix(int disp[10][10],int row,int col)
{
```