```
Code:
#include <stdio.h>
#include <stdlib.h>

int main() {
int *ptr, i , n1, n2;
printf("Enter size of Memory: ");
scanf("%d", &n1);

ptr = (int*) malloc(n1 * sizeof(int));
printf("Addresses of previous memory:\n");
for(i = 0; i < n1; ++i)
printf("%p\n", ptr + i);
printf("\nEnter the new size: ");
scanf("%d", &n2);

// reallocating the memory
ptr = realloc(ptr, n2 * sizeof(int));
printf("Addresses of new memory:\n");
for(i = 0; i < n2; ++i)
printf("%p\n", ptr + i);
free(ptr);
}
```

Output:
Enter size: 2
Addresses of previous memory:
26855472
26855476
Enter the new size: 4
Addresses of new memory: