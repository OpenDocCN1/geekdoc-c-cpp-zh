```
13. cout << endl << "\t";
```

```
#include <iostream>
using namespace std;
int main()
{
   double one(1.0), two(1.414), three(1.732),
   four(2.0), five(2.236);
   cout << "\t\n\\Square Root\n";
   cout << "\t1\" << one << endl
   << "\t2\" << two << endl
   << "\t3\" << three << endl
   << "\t4\" << four << endl
   << "\t5\" << five << endl;
   return 0;
}
```

3 * x
3 * x + y
(x + y) / 7 Note that x + y / 7 is not correct.
(3 * x + y) / (z + 2)

16. bcb c

17. (1/3) * 3 is equal to 0

Since 1 and 3 are of type int, the / operator performs integer division, which discards the remainder, so the value of 1/3 is 0, not 0.3333. This makes the value of the entire expression 0 * 3, which of course is 0.

```
#include <iostream>
using namespace std;
int main()
{
   int number1, number2;
   cout << "Enter two whole numbers: ";
   cin >> number1 >> number2;
   cout << number1 << " divided by " << number2
   << " equals " << (number1/number2) << endl
   << "with a remainder of " << (number1%number2)
   << endl;
   return 0;
}
```

19. a. 52.0