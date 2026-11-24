```
40. fun()
{
    lab:
    printf("Labels have function scope");
}
main()
{
    goto lab;
}
```

```
41. int var=100;
main()
{
    extern int var;
    extern int var;
    printf("The value of var is %d",var);
}
```

```
42. int var=200;
int var=250;
main()
{
    printf("Multiple definitions");
}
```

```
43. auto int var=200;
main()
{
    printf("The value of var is %d",var);
}
```

```
44. main()
{
    int exp=i=j=0;
    switch(exp)
    {
        case 1:
        {
            int j=2;
            printf("The value of j in case 1 is %d\n",j);
        }
        case 2:
        {
            printf("The value of j in case 2 is %d\n",j);
        }
    }
}
```

```
45. main()
{
    extern int var;
    printf("The value of var is %d",var);
}
```