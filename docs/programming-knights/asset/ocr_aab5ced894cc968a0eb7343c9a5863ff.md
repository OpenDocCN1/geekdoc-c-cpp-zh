Now, we can see that less work was done in this copying phase. When we access components through worker, they are really components of person1 from main. In this context, if print were to make changes to any component through worker, those changes would be reflected in main after print is finished. Of course, for the specific function print, we want to make sure that this function DOESN'T make any changes to the variable passed to it. We can ensure this with the key word const in the formal parameter list.

```
void print(const employee_t * worker) {
    printf("%d %s, hourly pay = $%.2f\n", (*worker).ID,
           (*worker).first, (*worker).last,
           (*worker).hourlypay);
}
```

(Clearly, if you do want the function to make changes, then const needs to be omitted.)

# Alternate Syntax for Pass by Reference Structs

It is common to pass structs by reference and declare pointers to structs. Since the syntax of using the star and the dot may seem awkward to some, C has alternate syntax to mean the same thing. In particular, an expression of the form:

```
(*worker).ID
```

can be replaced by an expression of the form

```
worker->ID
```

The idea here is that the arrow representation (a minus sign followed by a greater than sign) is more intuitive to the notion of a pointer. Most C programmers will use this latter syntax whenever possible.

# 16.3 Struct Example with Both Pass by Value and Reference

# Block Struct

In this example, we'll use the following struct that stores information about a block that a child might play with:

```
struct block {
    int number;
    char letter;
    char color[15];
};
```