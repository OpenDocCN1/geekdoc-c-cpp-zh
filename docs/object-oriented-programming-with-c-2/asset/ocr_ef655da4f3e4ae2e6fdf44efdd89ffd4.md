the corresponding member name e.empno refers to employee number, e.name refers to employee name and e.salary refers to the salary of employee.

It is important to note that e.empno is a variable of int type, e.name as an array of char type and e.salary is a variable of float type when taken in isolation.

We can even declare variables of structure type while defining the structure template itself. The syntax of this kind of declaration is as follows:

```
struct tag-name
{
data-type member1;
data-type member2;
data-type member3;
.
.
.
data-type membern;
} variable_1, variable_2,..., variable_n;
```

# EXAMPLE

```
struct emp
{
int empno;
char name[20];
float salary;
} e1, e2;
```

where e1 and e2 are variables of emp type.

**Definition of structure:** A structure can be defined to be a group of logically related data items, which may be of different types, stored in contiguous memory locations, sharing a common name, but distinguished by its members.

The following statements can be used to provide values to members of the structure variable:

```
e.empno = 121;
strcpy( e.name, "Raghav");
e.salary = 12000;
```

The locations allocated for e get filled up as follows:

| e.empno | e.name | e.salary |
|---|---|---|
| 121 | Raghav | 12000 |

The following statements are used to accept and display an employee's details:

```
cin >> e.empno >> e.name >> e.salary;
cout << e.empno << e.name << e.salary;
```