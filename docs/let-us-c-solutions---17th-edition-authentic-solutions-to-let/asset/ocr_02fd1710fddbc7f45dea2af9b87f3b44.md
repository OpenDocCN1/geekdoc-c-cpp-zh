```
/* Display all the elements of the student structure */
display();

/* Search data on year of Joining */
printf ("\nEnter the Year of Joining of the Student");
scanf ("%d", &y);
nameaccyear (y);

/* Search data based on roll number */
printf ("\nEnter the Roll Number of the Student");
scanf ("%d", &r);
dataaccrollno (r); /* roll number passed to function */
return 0;
}

void setstudentdata() /* Enter student data */
{
int i;
for (i = 0; i < 450; i++)
{
fflush (stdin); /* Flush the input buffer */
printf ("\nEnter the Roll NUmber of the student\n");
scanf ("%d", &s[i].r_n);
fflush (stdin);
printf ("Enter the name of the student\n");
scanf ("%s", s[i].name);
fflush (stdin);
printf ("Enter the name of the Department\n");
scanf ("%s", s[i].dep);
```