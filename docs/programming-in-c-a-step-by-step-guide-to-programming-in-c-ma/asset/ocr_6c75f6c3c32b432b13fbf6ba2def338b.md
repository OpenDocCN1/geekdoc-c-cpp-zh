```
exit(0);
}

temp = temp-> link;
temp-> data = n;
temp-> link = NULL;
}

return (p);
}
```

```
void printlist ( struct node *p )
{
printf("The data values in the list are\n");
while (p!= NULL)
{
printf("%d\t",p-> data);
p = p-> link;
}
}
```

```
void main()
{
int n;
int x;
struct node *start = NULL;
printf("Enter the nodes to be created \n"); scanf("%d",&n);
```