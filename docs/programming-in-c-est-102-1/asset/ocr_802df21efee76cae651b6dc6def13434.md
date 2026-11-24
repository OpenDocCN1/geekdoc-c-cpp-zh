# 5.1.6 NULL Pointer

A pointer that is not assigned any value but NULL is known as the NULL pointer. If you don't have any address to be specified in the pointer at the time of declaration, you can assign NULL value.

```
int *p=NULL;
```

In the most libraries, the value of the pointer is 0 (zero).

# Example 2: Demonstrating NULL pointer

```
#include<stdio.h>
int main(){
int *p = NULL;
printf("value is %d",p);
return 0;
}
```

# OUTPUT

```
value is 0
```

# 5.1.7 Working of Pointers

# 5.1.7.1 Pointer Example: Assigning addresses to Pointers

# Example 3:

```
#include<stdio.h>
int main()
{
int* pc, c;
c = 5;
pc = &c;
printf("The value of c is %d \n", c);
printf("The value of pc is %u which is the address \n", pc);
return 0;
}
```

# OUTPUT

```
The value of c is 5
The value of pc is 3775546876 which is the address
```