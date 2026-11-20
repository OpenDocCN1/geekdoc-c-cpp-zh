```
printf("\nEnter the %d row elements.\n", i);
for (j = 0; j <= 4; j++)
{
scanf ("%d", &p[i][j]);
}
}
/* Print matrix as entered */
printf("\nMatrix elements as entered:");
for (i = 0; i <= 3; i++)
{
printf ("\nThe %d row elements.", i);
for (j = 0; j <= 4; j++)
printf ("%d", p[i][j]);
}
printf ("\n");
/* Function call to left shift rows */
swap (p); /* Base address of array passed to function */
/* Print new matrix after left shifting */
printf ("\nMatrix after left shifting the row elements:");
for (i = 0; i <= 3; i++)
{
printf ("\nThe %d row elements.", i);
for (j = 0; j <= 4; j++)
printf ("%d", p[i][j]);
}
return 0;
```