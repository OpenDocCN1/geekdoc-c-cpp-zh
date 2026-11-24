```
int main()
{
struct account
{
unsigned number;
char name[15];
int balance;
};
static struct account a1 = {001, "VASU", 1000};
static struct account a2 = {002, "RAM", 2000};
a1.balance+=1000;
a2.balance=500;
printf("/a/c No:=%u\t Name:=%s\t Balance:=%d\n",
a1.number, a1.name, a1.balance);
printf("/a/c No:=%u\t Name:=%s\t balance:=%d\n",
a2.number, a2.name, a2.balance);
}
```

| Result of program |
|---|
| A/c No:=1 Name:=VASU Balance:=2000 |
| A/c No:=2 Name:=RAM Balance:=1500 |

A simple program was written for a bank transaction. For a deposit we write
a1.balance = a1.balance + 1000;
Therefore the balance is updated. Similarly, when an amount is withdrawn then the balance is adjusted. However, in practice the user cannot write a program for each credit and deposit. We will develop a program soon which will not require the user to do programming.

# ARRAY OF STRUCTURES

Let us now create an array of structures for the account. This is nothing but an array of accounts, declared with size. Let us restrict the size to 5. The records will be created by using keyboard entry. The program is given below:

```
/*Example E14x2 - to demonstrate structures*/
#include<stdio.h>
int main()
{
struct account
{
unsigned number;
char name[15];
int balance;
}a[5];
int i;
for(i=0; i<4; i++)
{
```