# ## 9.2.3 Operations on Structures

The operations that can be performed on an object (i.e. variable or constant) of a structure type are classified into two categories:

+   1. Aggregate operations
+   2. Segregate operations

# ### 9.2.3.1 Aggregate Operations

An aggregate operation treats an operand as an entity and operates on the entire operand as a whole instead of operating on its constituent members. The four aggregate operations that can be applied on an object of a structure type are as follows:

+   1. Accessing members of an object of a structure type
+   2. Assigning a structure object to a structure variable
+   3. Address of a structure object
+   4. Size of a structure (i.e. either structure type or a structure object)

# #### 9.2.3.1.1 Accessing Members of an Object of a Structure Type

The members of a structure object can be accessed by using:

+   1. Direct member access operator (i.e., also known as dot operator).
+   2. Indirect member access operator** (i.e. ->, also known as arrow operator).

The important points about the use of a dot operator are as follows:

+   1. The dot operator accesses a structure member via structure object name while the arrow operator accesses a structure member via a pointer to the structure. The general form of using a dot operator is:
+      structure_object_name.structure_member_name
+   2. The dot operator is a binary operator.
+   3. The first operand of the dot operator should have qualified or unqualified structure type and the second operand should be the name of a member of that type. The piece of code in Program 9-5 illustrates the use of the dot operator.

| Line | Prog 9.5.c | Output window |
| :--- | :--- | :--- |
| 1 | //Use of dot operator | Enter values of translation vector: |
| 2 | #include<stdio.h> | 4 2 |
| 3 | struct coord | After translation, coordinates are: |
| 4 | { | P1(8.7) |
| 5 | int x,y; | P2 (8.5) |
| 6 | }; | Remarks: |
| 7 | main() | • In line number 15, the |
| 8 | { | first operand of each |
| 9 | struct coord p1={4.5}; //<= p1 is a variable of type struct coord | dot operator is of un- |
| 10 | struct coord p12={2.3}; //<=p12 is a qualified constant of type struct coord | qualified structure type |
| 11 | int tx, ty; | (i.e. struct coord) |

** Refer Section 9.3.2 for a description on indirect member access operator.