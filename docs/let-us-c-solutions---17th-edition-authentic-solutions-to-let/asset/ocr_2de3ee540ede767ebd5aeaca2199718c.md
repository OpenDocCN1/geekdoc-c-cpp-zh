```
```c
printf ("\nNo of tests : %d", cp[j].notest);
printf ("\nAverage : %f", cp[j].avgrun);
}
}
/* Function to set the values of the structure */
void setdata()
{
int i;
for (i = 0; i < 3; i++)
{
printf ("\nEnter the name:");
scanf ("%s", &cp[j].name);
fflush (stdin);
printf ("\nEnter the age:");
scanf ("%d", &cp[j].age);
fflush (stdin);
printf ("\nEnter the total number of test matches played:");
scanf ("%d", &cp[j].notest);
fflush (stdin);
printf ("\nEnter the avergage number of runs:\n");
scanf ("%f", &cp[j].avgrun);
fflush (stdin);
}
}
```
```

(e) There is a structure called employee that holds information like employee code, name and date of joining. Write a program to create an array of structures and enter some data into it. Then ask the user to enter current date. Display the names of those employees whose tenure is greater than equal to 3 years.