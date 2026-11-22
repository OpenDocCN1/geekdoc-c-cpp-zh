# continue statement enclosed in inner loop:

```
for(initialization1; test-expression1; updation1)
{
    for(initialization2; test-expression2; updation2)
    {
        if (test-expression3)
            continue;
        statements-2;
    }
    statements-1;
}
```

# continue statement enclosed in outer loop:

```
for(initialization1; test-expression1; updation1)
{
    for(initialization2; test-expression2; updation2)
    {
        statements2;
    }
    if (test-expression3)
        continue;
}
statements;
```

# Program 6.14 To Illustrate continue Statement in the Case of Nested Loops

```
#include <iostream.h>
int main(void)
{
    int number, i, j, sum, count;
    for(i = 1; i <= 2; i++)
    {
        sum = 0;
        count = 0;
        cout << "Enter five numbers for set-number" << i << endl;
        for(j = 1; j <= 5; j++)
        {
            cin >> number;
            if (number < 0)
                continue;
            count++;
            sum = sum + number;
        }
        cout << "sum of" << count << "+ve numbers in set-number"
        << i << "=" << sum << endl;
    }
}
```