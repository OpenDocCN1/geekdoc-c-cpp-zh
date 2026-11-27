body of a loop. For example, look at the following code:

```
for (number = 1; number <= 5; number++)
```

The counter variable in this loop is number. In addition to controlling the number of iterations, it is also used in the body of the loop. This loop will produce the following output:

1 2 3 4 5

As you can see, the loop displays the contents of the number variable during each iteration.

Program 5-9 is a new version of Program 5-5 that displays the numbers 1–5 and their squares by using a for loop instead of a while loop.

# Program 5-9

```
// This program uses a for loop to display the numbers 1-5
// and their squares.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
    int num;

    cout << "Number\tSquared\n";
    cout << "----------------\n";

    for (num = 1; num <= 5; num++)
        cout << num << "\t" << (num * num) << endl;

    return 0;
}
```

# Program Output

| Number | Squared |
|---|---|
| 1 | 1 |
| 2 | 4 |
| 3 | 9 |
| 4 | 16 |
| 5 | 25 |