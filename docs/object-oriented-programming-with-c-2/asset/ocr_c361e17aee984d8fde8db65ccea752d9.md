```
return 0;
}
```

# Input-Output:

Details of the employee e1
123 Harshith 23456
Details of the employee e2
124 0
Details of the employee e3
0 0

Note: The members of a structure variable can not be initialized selectively.

# 10.5 Operations on Structures

The no. of operations which can be performed over structures is limited. Following are the permissible operations:

+   1. Accessing the individual members of a structure variable with the help of member operator (Dot operator).

# EXAMPLE

In the case of a variable of type emp,

```
emp e;
e.empno = 10;
```

10 is assigned to empno member of e .

```
strcpy(e.name, "Ram");
```

The string "Ram" is copied to name member of e.

+   2. Assigning one structure variable to another of the same type.

# EXAMPLE

```
emp e1= { 12, "Ram", 2900}, e2;
e2 = e1;
```

e1 has been assigned to e2.

+   3. Retrieving the size of a structure variable using sizeof() operator.

```
emp e;
int s;
s = sizeof(e);
```

+   4. Retrieving the address of a structure variable using & (address of) operator.

```
emp e;
&e gives the address of e.
```

+   5. Passing and returning a structure variable value to and from a function.

+   6. Checking whether two structure variables of same type are equal using == if s1 and s2 are two variables of the same structure type, s1==s2 returns 1 if all the members of s1 are equal to the corresponding members of s2, otherwise it returns 0.