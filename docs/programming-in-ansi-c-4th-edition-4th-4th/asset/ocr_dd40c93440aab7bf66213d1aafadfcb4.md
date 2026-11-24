```
scanf("%s %d %d %f",
person.name,
&person.day,
&person.month,
&person.year,
&person.salary);
printf("%s %d %d %f",
person.name,
person.day,
person.month,
person.year,
person.salary);
}
```

Output
Input Values
M.L.Goel 10 January 1945 4500
M.L.Goel 10 January 1945 4500.00

Fig. 10.1 Defining and accessing structure members

# 10.5 STRUCTURE INITIALIZATION

Like any other data type, a structure variable can be initialized at compile time.

```
main()
{
struct
{
int weight;
float height;
}
student = {60, 180.75};
......
}
```

This assigns the value 60 to student.weight and 180.75 to student.height. There is a one-to-one correspondence between the members and their initializing values.

A lot of variation is possible in initializing a structure. The following statements initialize two structure variables. Here, it is essential to use a tag name.

```
main()
{
struct st_record
{
```

```
int weight;
float height;
};
struct st_record student1 = { 60, 180.75 };
struct st_record student2 = { 53, 170.60 };
......
}
```

Another method is to initialize a structure variable outside the function as shown below:

```
struct st_record
{
int weight;
float height;
} student1 = (60, 180.75);
main()
{
struct st_record student2 = {53, 170.60};
......
}
```

C language does not permit the initialization of individual structure members within the template. The initialization must be done only in the declaration of the actual variables. Note that the compile-time initialization of a structure variable must have the following elements:

+   1. The keyword struct.
+   2. The structure tag name.
+   3. The name of the variable to be declared.
+   4. The assignment operator =
+   5. A set of values for the members of the structure variable, separated by commas and enclosed in braces.
+   6. A terminating semicolon.

# Rules for Initializing Structures

There are a few rules to keep in mind while initializing structure variables at compile-time.
1. We cannot initialize individual members inside the structure template.
2. The order of values enclosed in braces must match the order of members in the structure definition.
3. It is permitted to have a partial initialization. We can initialize only the first few members and leave the remaining blank. The uninitialized members should be only at the end of the list.
4. The uninitialized members will be assigned default values as follows: