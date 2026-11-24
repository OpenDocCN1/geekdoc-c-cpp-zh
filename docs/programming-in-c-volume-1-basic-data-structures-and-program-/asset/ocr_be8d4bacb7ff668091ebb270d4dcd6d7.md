```
#include <stdio.h>
int main(void)
{
    int a;
    printf("Input day of the week: ");
    scanf("%d",&a);
    switch (a)
    {
    case 1: printf("Monday: meeting\n");
    case 2: printf("Tuesday: teaching\n");
    case 3: printf("Wednesday: lecture\n");
    case 4: printf("Thursday: office work\n");
    case 5: printf("Friday: teaching\n");
    case 6: printf("Saturday: seminar\n");
    case 7: printf("Sunday: field trip\n");
    default: printf("Invalid input\n");
    }
    return 0;
}
```

> Program result :
> Input day of the week: 3
> Wednesday: lecture
> Thursday: office work
> Friday: teaching
> Saturday: seminar
> Sunday: field trip
> Invalid input

Figure 5.25: Mr. Brown's weekly schedule querying program.

of the switch statement was not consistent with the logic of the flowchart. Hence, the grammar model of switch statements needed to be updated.

# 5.3.2.3 Refined switch statements model and grammar representation

Mr. Brown thought that an interruption mechanism was necessary for switch statements. After statements in a case were executed as required, the program should be able to jump out of the switch statement as shown in Figure 5.26. This interruption

![](bbox=[0.16, 0.61, 0.9, 0.86])

Figure 5.26: Logical flow of switch statements.