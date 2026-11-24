```
```c
struct account
{
    unsigned number ;
    char name [15];
    int balance ;
};
struct deposit
{
    struct account ac;
    int amount ;
    int years ;
};
struct loan
{
    struct deposit dep ;
    int amount;
    char date [10];
};
```
```

You see that `struct deposit` is included as a member of loan.

Let us declare:

```
```c
struct loan loan1;
```
```

Now to access loan amount we have to specify:

```
```c
loan1 . amount
```
```

To access deposit amount, we have to specify

```
```c
loan1 . dep . amount
```
```

To access the balance we have to specify

```
```c
loan1 . dep . ac . balance
```
```

Therefore usage of the same variable name `amount` has not resulted in a conflict, since it has to be seen in which context it is defined. Thus structures can be used within structures without difficulty.

# APPLICATION OF STRUCTURES

Structures as you know can be used for database management. They can be used in several applications such as libraries, departmental stores, banking etc. Structures are also used in C++. The syntax of structures is similar to classes in C++. Structures contain data, but classes contain data and functions.

Structures are also used in a variety of other applications such as

+   * graphics
+   * formatting floppy discs
+   * mouse movement
+   * payroll

Thus structure is a very useful construct.