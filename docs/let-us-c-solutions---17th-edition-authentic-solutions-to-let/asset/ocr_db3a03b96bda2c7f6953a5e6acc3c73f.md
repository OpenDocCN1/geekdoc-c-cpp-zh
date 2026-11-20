```
}
void setcustdata()
{
int i;
for (i = 0; i < 200; i++)
{
printf ("\n\nEnter Account number of the Customer\n\n");
scanf ("%d", &cust[i].acc_no);
fflush (stdin);
printf ("\nEnter the name of the Customer\n\n");
scanf ("%s", cust[i].name);
fflush (stdin);
printf ("\nEnter balance amount in account\n\n");
scanf ("%f", &cust[i].bal_acc);
}
}
```

(c) An automobile company has serial number for engine parts starting from AA0 to FF9. The other characteristics of parts are Year of manufacture, material and quantity manufactured.

+   (1) Specify a structure to store information corresponding to a part.

+   (2) Write a program to retrieve information on parts with serial numbers between BB1 and CC6.

Program:

```
/* Create structure to store engine parts data */
```

# #include <stdio.h>

```
struct automobile
{
int s_no;
```