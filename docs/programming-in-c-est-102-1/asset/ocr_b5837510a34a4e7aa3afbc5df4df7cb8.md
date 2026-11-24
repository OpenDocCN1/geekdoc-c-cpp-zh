```
printf("Branch of Student 1: %s\n", s1.branch);
return 0;
}
```

# OUTPUT

```
Name of Student 1: john
Gender of Student 1: Male
Age of Student 1: 18
Branch of Student 1: ECE
```

# Example 17: Declaring Structure variables with structure definition

```
#include<stdio.h>
#include<string.h>
struct Student
{
char name[25];
int age;
char branch[10];
char gender[10];
}s1;
int main()
{
s1.age = 18;
strcpy(s1.name, "john");
strcpy(s1.branch, "ECE");
strcpy(s1.gender, "Male");
printf("Name of Student 1: %s\n", s1.name);
printf("Gender of Student 1: %s\n", s1.gender);
printf("Age of Student 1: %d\n", s1.age);
printf("Branch of Student 1: %s\n", s1.branch);
return 0;
}
```

# OUTPUT

```
Name of Student 1: john
Gender of Student 1: Male
```