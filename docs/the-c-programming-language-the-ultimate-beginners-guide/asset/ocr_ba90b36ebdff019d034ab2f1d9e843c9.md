```
11		return(0);
12	}
13
14
```

This statement creates a variable named *my\_bank* of the *record* structure type. To access the structure’s members, you need to reference both the variable name, as well as the member name. Let’s add two new lines. The structure variable name comes first, then a dot, then the member name. They must be assigned values equal to the variable type. In this case, an integer and a floating point value.

```
1	#include <stdio.h>
2
3	int main()
4	{
5		struct record {
6			int account;
7			float balance;
8		};
9		struct record my\_bank;
10
11		my\_bank.account = 123456;
12		my\_bank.balance = 6543.21;
13
14		return(0);
15	}
16
17
```

Save these changes, and then build and run the code. To create another record structure variable called *your\_bank*, you simply have to echo the existing statements. You can also fill the members in that structure simply by copying the previous statements and replacing *`my\_bank`* with *`your\_bank`*.

```
1	#include <stdio.h>
2
3	int main()
4	{
5		struct record {
6			int account;
7			float balance;
8		};
9		struct record my\_bank;
10		struct record your\_bank;
11
12		my\_bank.account = 123456;
13		my\_bank.balance = 6543.21;
14		printf("In account %d I have %.2f\n",my\_bank.account,my\_bank.balance)
```