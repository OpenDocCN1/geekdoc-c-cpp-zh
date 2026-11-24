```
int empno;
char name[30];
int basic;
int hra;
};
void main()
{
int i,j,n,net[50];
float avg;
employee e[50];
printf("\nEnter the number of employees:");
scanf("%d", &n);
printf("\nEnter Empno.\tName\tBasic\tHra of each employee:\n"); for(i=0;i<n;i++)
{
scanf("%d",&e[i].empno);
gets(e[i].name);
scanf("%d",&e[i].basic);
scanf("%d",&e[i].hra);
net[i]= e[i].basic+e[i].hra;
avg=avg+net[i];
avg=avg/n;
printf("\nEmpno.\tName\tNetpay\n");
for(i=0;i<n;i++)
{
```