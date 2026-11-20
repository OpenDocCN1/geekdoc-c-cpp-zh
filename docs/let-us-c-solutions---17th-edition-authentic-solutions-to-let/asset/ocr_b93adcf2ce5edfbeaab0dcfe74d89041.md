# CHAPTER ELEVEN

# Data Types Revisited

[A] What will be the output of the following programs:

```
(a) #include <stdio.h>
int i = 0;
void val();
int main()
{
printf ("main',s i = %d\n", i);
i++;
val();
printf ("main',s i = %d\n", i);
val();
return 0;
}
void val()
{
i = 100;
printf ("val',s i = %d\n", i);
i++;
}
```

Output:

main',s i = 0
val',s i = 100
main',s i = 101
val',s i = 100