```
{
int x;
printf("enter deposit made");
scanf("%d", &x);
y.balance+=x;
return y;
}
```

| Result of program |
| :--- |
| A/c No:=1 Name:=Vasu Balance:=1000 |
| enter deposit made 6700 |
| A/c No:=1 Name:=Vasu Balance:=7700 |

If we want to pass a structure, the called function should also know the structure and hence the structure has to be declared before the main function. Therefore structure account has been declared as a global structure. The function credit is declared with return data type structure as follows:

```
struct account credit(struct account x);
```

Thus we pass and return struct account. Then credit is called by simply passing structure a1. In the called program, the deposit is added to the balance and updated. This is returned to the int main() where the updated record is printed.

# STRUCTURE POINTERS

We know how to declare printers to various data types and arrays. Similarly pointers to structures can also be declared. For instance, in the case of the structure account, we can declare a pointer as given below:

```
struct account a1 = { 1, "Vasu", 1000 };
struct account * sp;
struct sp = &a1;
```

Now sp is a pointer to structure. Therefore if we assume structure as another basic data type, declaring it as an array and declaring it as a pointer etc. follow the same rules. Structure is in fact a user defined data type.

Access to individual elements of a structure defined in the form of a pointer is similar, but instead of dot we use an arrow pointer ->. Arrow pointer is formed by typing minus followed by the greater sign. However, on to the left of the arrow operator there must be a pointer to a structure. The example will clarify the point.

```
/*Example E14x5- structure pointers */
#include<stdio.h>
int main()
{
struct account
{
```