```
scanf("%d%d",&p1.x,&p1.y);
printf("Enter the second point(x2,y2):");
scanf("%d%d",&p2.x,&p2.y);
p3.x=p1.x+p2.x;
p3.y=p1.y+p2.y;
printf("New point after addition(x3,y3) is(%d,%d) :\n"p3.x,p3.y);
return 0;
}
```

# OUTPUT

```
Enter the first point(x1,y1):3 4
Enter the second point(x2,y2):5 6
New point after addition(x3,y3) is:(8,10)
```

| Experiment 14: | Using structure, read and print data of n employees (Name, Employee Id and Salary). |
|---|---|

```
/*Using structure, read and print data of n employees (Name, Employee Id and Salary)*/
#include<stdio.h>
struct employee
{
char name[20];
int employid;
float salary;
};
int main()
{
int i,n;
printf("Enter number of employee whose date needs to be generated: ");
scanf("%d",&n);
struct employee emp[n];
for(i = 0; i < n; i++)
{
printf("\nEnter details of employee %d\n",i+1);
printf("Enter employee name: ");
```