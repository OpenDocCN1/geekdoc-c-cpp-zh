```
unsigned number;
char name[15];
int balance;
}a5;
static struct account a1 = {001, "VASU", 1000};
struct account *sp;
sp=&a1;
printf("/A/C No:=%u\t Name:=%s\t Balance:=%d\n",
sp->number, sp->name, sp->balance);
a5=*sp;
printf("/A/C No:=%u\t Name:=%s\t Balance:=%d\n",
a5.name, a5.balance);
}
```

| Result of program |
|---|
| A/C No:=1 Name:=VASU Balance:=1000 |
| A/C No:=1 Name:=VASU Balance:=1000 |

In this program sp is a pointer to structure account, and therefore sp is assigned the address of structure a1. Then the contents of structure *sp are printed. The elements of *sp are copied to a5 and then printed (to demonstrate copying of structures). Note the difference between the notations when accessing elements of a structure and a structure pointer.

# PASSING STRUCTURE BY REFERENCE

Structures can be passed by reference. Remember however, that the structure should be defined as a global variable. The following passes structure by reference, and withdrawal of money is processed in the called function.

```
/*program E14x6 - structure pointers & functions*/
#include<stdio.h>
struct account
{
unsigned number;
char name[15];
int balance;
};
int main()
{
static struct account a1 = {001, "VASU", 1000};
static struct account debit(struct account *sp, int y);
int deb;
printf("Enter amount to be withdrawn");
scanf("%d", &deb);
printf("/A/C No:=%u\t Name:=%s\t Balance:=%d\n",
al.number, al.name, al.balance);
}
struct account debit(struct account *x, int y)
```