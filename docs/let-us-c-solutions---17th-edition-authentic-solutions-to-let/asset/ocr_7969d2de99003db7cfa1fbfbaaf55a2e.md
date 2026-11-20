```
int main()
{
int c, d, e;
printf("\nEnter the number at location C:");
scanf("%d", &c);
printf("\nEnter the number at location D:");
scanf("%d", &d);
e = c;
c = d;
d = e;
printf("New Number at location C = %d\n", c);
printf("New Number at location D = %d\n", d);
return 0;
}
```

# CHAPTER THREE

# Decision Control Instruction

[A] What will be the output of the following programs:

(a) #include <stdio.h> int main()

```
{
int a = 300, b, c;
if (a >= 400)
b = 300;
c = 200;
printf("%d %d\n", b, c);
return 0;
}
```