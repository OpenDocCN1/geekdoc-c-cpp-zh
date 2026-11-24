![](bbox=[0.4, 0.08, 0.75, 0.18])

To access a variable that a pointer points to, we use the unary * operator—the dereference or indirection operator. The expression *intPtr denotes the variable pointed to by intPtr. In our example, intPtr currently points to beta, so the statement

```
*intPtr = 28;
```

Indirect addressing Accessing a variable in two steps by first using a pointer that gives the location of the variable. Direct addressing Accessing a variable in one step by using the variable name.

dereferences intPtr and stores the value 28 into beta. This statement represents indirect addressing of beta: The machine first accesses intPtr, then uses its contents to locate beta. In contrast, the statement

```
beta = 28;
```

represents direct addressing of beta. Direct addressing is like opening a post office box (P.O. Box 15, for instance) and finding a package, whereas indirect addressing is like opening P.O. Box 23 and finding a note that says your package is sitting in P.O. Box 15.

Continuing with our example, if we execute the statements

```
*intPtr = 28;
cout << intPtr << endl;
cout << *intPtr << endl;
```

then the output is

```
5008
28
```

The first output statement prints the contents of intPtr (5008); the second prints the contents of the variable pointed to by intPtr (28).

Pointers can point to any type of variable. For example, we can define a pointer to a struct as highlighted here:

```
struct PatientRec
{
   int idNum;
   int height;
   int weight;
};
PatientRec patient;
PatientRec *patientPtr = &patient;
```

The expression *patientPtr denotes a struct variable of type PatientRec. Furthermore, the expressions (*patientPtr).idNum, (*patientPtr).height, and (*patientPtr).