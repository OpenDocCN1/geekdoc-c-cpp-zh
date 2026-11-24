Result of Program
prime numbers are:
p1=2 p2=3 p3=5 p4=7 p5=11 p6=13 p7=17
p8=19 p9=23 p10=29 p11=31 p12=37 p13=41 p14=43
p15=47 p16=53 p17=59 p18=61 p19=67 p20=71 p21=73
p22=79 p23=83 p24=89 p25=97 p26=101 p27=103 p28=107
p29=109 p30=113 p31=127

# FINDING THE Kth SMALLEST ELEMENT IN A GIVEN SET OF NUMBERS

# Problem Definition

A set of numbers is given here, and required to find the Kth smallest element. Therefore the numbers can be arranged in ascending order. Once they are arranged in an array, then the Kth smallest element is the K-1st element in the array, since the 0th element is the first smallest element, the 1st element is the second smallest element and so on.

+   Step 1: Get the numbers.
+   Step 2: Sort them in ascending order.
+   Step 3: Ask for the K value.
+   Step 4: Print the value.

The program is given below:

```
/*Example A4x4*/
/*To find the nth smallest element*/
#include <stdio.h>
#define SIZE 6
int main()
{
    int fa[SIZE];
    int i,n;
    void find(int n, int fa[SIZE]);
    printf("enter the numbers\n");
    for(i=0; i<=SIZE-1; i++)
    scanf("%d", &fa[i]);
    printf("nth smallest element is to be found-enter n \n");
    scanf("%d", &n);
    if (n<1 || n>SIZE)
    printf("invalid index! try again\n");/*error check*/
    else
    find(n, fa);
}
void find(int n, int a[])
{
    int i, j, temp;
```