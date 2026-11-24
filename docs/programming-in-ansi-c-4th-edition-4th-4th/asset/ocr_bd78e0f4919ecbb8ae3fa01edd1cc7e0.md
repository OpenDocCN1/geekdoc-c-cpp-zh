```
struct salary
{
.....
struct
{
int dearness;
}
......
allowance,
arrears;
};
employee[100];
```

The inner structure has two variables, allowance and arrears. This implies that both of them have the same structure template. Note the comma after the name allowance. A base member can be accessed as follows:

```
employee[1].allowance.dearness
employee[1].arrears.dearness
```

We can also use tag names to define inner structures. Example:

```
struct pay
{
int dearness;
int house_rent;
int city;
};
struct salary
{
char name;
char department;
struct pay allowance;
struct pay arrears;
};
struct salary employee[100];
```

pay template is defined outside the salary template and is used to define the structure of allowance and arrears inside the salary structure.
It is also permissible to nest more than one type of structures.

```
struct personal_record
{
struct name_part name;
struct addr_part address;
struct date date_of_birth;
......
};
struct personal_record person1;
```

The first member of this structure is name, which is of the type struct name_part.
Similarly, other members have their structure types.

> NOTE: C permits nesting upto 16 levels. However, C99 allows 63 levels of nesting.

# 10.11 STRUCTURES AND FUNCTIONS

We know that the main philosophy of C language is the use of functions. And therefore, it is natural that C supports the passing of structure values as arguments to functions. There are three methods by which the values of a structure can be transferred from one function to another.

+   1. The first method is to pass each member of the structure as an actual argument of the function call. The actual arguments are then treated independently like ordinary variables. This is the most elementary method and becomes unmanageable and inefficient when the structure size is large.

+   2. The second method involves passing of a copy of the entire structure to the called function. Since the function is working on a copy of the structure, any changes to structure members within the function are not reflected in the original (in the calling function). It is, therefore, necessary for the function to return the entire structure back to the calling function. All compilers may not support this method of passing the entire structure as a parameter.

+   3. The third approach employs a concept called pointers to pass the structure as an argument. In this case, the address location of the structure is passed to the called function. The function can access indirectly the entire structure and work on it. This is similar to the way arrays are passed to function. This method is more efficient as compared to the second one.

In this section, we discuss in detail the second method, while the third approach using pointers is discussed in the next chapter, where pointers are dealt in detail.
The general format of sending a copy of a structure to the called function is:

```
data_type function_name(struct_type st_name)
{
......
return(expression);
}
```

The following points are important to note:

+   1. The called function must be declared for its type, appropriate to the data type it is expected to return. For example, if it is returning a copy of the entire structure, then it must be declared as struct with an appropriate tag name.

+   2. The structure variable used as the actual argument and the corresponding formal argument in the called function must be of the same struct type.

+   3. The return statement is necessary only when the function is returning some data back to the calling function. The expression may be any simple variable or structure variable or an expression using simple variables.