if op has left associativity, the expression is evaluated as
(operand1 op operand2) op operand3
whereas, if op has right associativity, the implied order of evaluation is
operand1 op (operand2 op operand3)

# Manipulating Whole Structures

The name of a structure type variable used with no component selection operator refers to the entire structure. A new copy of a structure's value can be made by simply assigning one structure to another as in the following statement:

```
previous_planet = current_planet;
```

We will see other instances of the manipulation of whole structures in the next section when we study the use of structures as input and output parameters of functions and as function result types.

# Program Style Naming Convention for Types

When we write programs that define new types, it is easy to confuse type names and variable names. To help reduce confusion, in this text we use user-defined type names that use lowercase letters and end in the suffix _t (a practice recommended in some industrial software design environments).

# EXERCISES FOR SECTION 10.1

# Self-Check

+   1. Define a type named long_lat_t that would be appropriate for storing longitude or latitude values. Include components named degrees (an integer), minutes (an integer), and direction (one of the characters 'N', 'S', 'E', or 'W').

+   2. The following are a type to represent a geographic location and a variable of this hierarchical structure type. We will assume that STRSIZ means 20.

```
typedef struct {
    char    place[STRSIZ];
    long_lat_t longitude,
              latitude;
} location_t;

location_t resort;
```