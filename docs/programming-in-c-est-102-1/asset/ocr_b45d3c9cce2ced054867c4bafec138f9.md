```
// entering the elements of B matrix
printf("enter the elements row by row for B matrix: \n");
for(i=0;i<row;i++)
{
for(j=0;j<col;j++)
{
scanf("%d",&b[i][j]);
}
}
// Display A matrix
printf("Display A matrix: \n");
for(i=0;i<row;i++)
{
printf("\n");
for(j=0;j<col;j++)
{
printf("%5d",a[i][j]);
}
}
printf("\n");
// Display B matrix
printf("Display B matrix: \n");
for(i=0;i<row;i++)
{
printf("\n");
for(j=0;j<col;j++)
{
printf("%5d",b[i][j]);
}
}
printf("\n");
//Adding A and B matrix to get C matrix
for(i=0;i<row;i++)
{
```