```
return b;
}
```

```
Result of program
A/c No:=1       Name:=VASU       Balance:=1000
Enter account number
1
Enter name in caps
VASU
enter deposit made
4600
A/c No:=1       Name:=VASU       new balance:=5600
```

Now look at the program carefully. A function prototype has been declared in main() as given below:

```
int credit(unsigned a, char *n, int d);
```

Here there is no reference to structure at all. A structure a1 is passed to function credit by passing individual elements of a structure. In function credit these values are received. Then the deposit is entered and added to the balance after checking the correctness of the details of account. The new balance is returned to main and stored in a1.

# PASSING STRUCTURES TO FUNCTIONS

Passing each member of the structure is a tedious job. The entire structure can instead be passed to the function making for easy handling. The above example can be altered by passing an entire structure, as given below.

```
/*Example E14x4 - passing entire structure to function*/
#include<stdio.h>
struct account
{
unsigned number;
char name[15];
int balance;
};
int main()
{
static struct account a1= {001, "Vasu", 1000};
struct account credit(struct account x);
printf("/a/c No:=%d Name:=%s Balance:=%d\n",
al.number, al.name, al.balance);
al=credit(a1);
printf("/a/c No:=%d Name:=%s Balance:=%d\n",
al.number, al.name, al.balance);
}
struct account credit(struct account y)
```