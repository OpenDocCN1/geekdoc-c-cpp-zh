# #include <stdio.h>

```
int main()
{
int no;
printf ("nEnter any number:");
scanf ("%d", &no);
if (no < 0)
no = no * -1;
printf ("The absolute value of given number is %d\n", no);
return 0;
}
```

(e) Given the length and breadth of a rectangle, write a program to find whether the area of the rectangle is greater than its perimeter. For example, the area of the rectangle with length = 5 and breadth = 4 is greater than its perimeter.

Program:

/* Find whether area of rectangle is greater than its perimeter */

# #include <stdio.h>

```
int main()
{
int l, b, area, peri;
printf ("nEnter length and breadth of the rectangle:");
scanf ("%d %d", &l, &b);
area = l * b;
peri = 2 * (l + b);
if (area > peri)
printf ("area is greater than perimeter\n");
```