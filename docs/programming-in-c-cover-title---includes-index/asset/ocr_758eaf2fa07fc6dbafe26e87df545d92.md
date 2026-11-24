```
52. #define struct union
struct type
{
char a;
int b;
float c;
};
main()
{
printf("The size of defined structure type is %d", sizeof(struct type));
}
```

```
53. typedef struct union;
struct type
{
char a;
int b;
float c;
};
main()
{
printf("The size of defined structure type is %d", sizeof(struct type));
}
```

```
54. enum color (red, green, blue);
main()
{
printf("The values of enumeration constants are %d %d %d", red, green, blue);
}
```

```
55. enum color (red, green-red, blue-green);
main()
{
printf("The values of enumerations constants are %d %d %d", red, green, blue);
}
```

```
56. enum values {a, b=32767, c};
main()
{
printf("Values of enumeration constants are %d %d %d", a, b, c);
}
```

```
57. enum values {a=2, b=3, c};
main()
{
int var=7, res1, res2;
res1=var%=b;
res2=res1%=res2;
printf("The values of res1 and res2 are %d and %d", res1, res2);
}
```