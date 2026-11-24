
allocated. Each procedure or function has a fixed activation record, which contains space for the local variables and parameters, and possibly the return address for proper return from calls. Global variables are defined by COMMON statements, and they are determined by pointers to a common area. Thus, the general form of the runtime environment for a FORTRAN program with subroutines S1 ... Sn is as shown in Figure 10.5.

| COMMON area |
| --- |
| Activation record of main program |
| Activation record of S1 |
| Activation record of S2 |
| etc. |

### Figure 10.5 The runtime environment of a FORTRAN program with subprograms S1 ... S2

Each activation record, moreover, is broken down into several areas, as shown in Figure 10.6.

| space for local variables |
| --- |
| space for passed parameters |
| return address |
| temporary space for expression evaluation |

### Figure 10.6 The component areas of an activation record

When a call to a procedure S occurs, the parameters are evaluated, and their locations (using pass by reference) are stored in the parameter space of the activation record of S. Then, the current instruction pointer is stored as the return address, and a jump is performed to the instruction pointer of S. When S exits, a jump is performed to the return address. If S is a function, special arrangements must be made for the returned value; often it is returned in a special register, or space can be reserved for it in the activation record of the function or the activation record of the caller. Note that all nonlocal references must be to the global COMMON area, so no closure is needed to resolve these references. Thus, no extra bookkeeping information is necessary in an activation record to handle nonlocal references.

As an example, consider the following FORTRAN program:

```
REAL TABLE(10), MAXVAL
READ *, TABLE(1), TABLE(2), TABLE(3)
CALL LRGST(TABLE, 3., MAXVAL)
PRINT *, MAXVAL
END
SUBROUTINE LRGST(A, SIZE, V)
INTEGER SIZE
REAL A(SIZE), V
INTEGER K
V = A(1)
DO 10 K = 1, SIZE
IF (A(K) GT. V) V = A(K)
10 CONTINUE
RETURN
END
```

The environment of this program would look as shown in Figure 10.7, where we have added pointers indicating location references that exist immediately after the call to LRGST from the main program.

![](img/85124354cf8e5cf8b578cdba2a298d9b_465_0.png)

### Figure 10.7 The runtime environment immediately after a call to the subroutine LRGST

## 10.4.2 Stack-Based Runtime Environments

In a block-structured language with recursion, such as C and other Algol-like languages, activations of procedure blocks cannot be allocated statically. Why? Because a procedure may be called again before its previous activation is exited, so a new activation must be created on each procedure entry. As you have seen, this can be done in a stack-based manner, with a new activation record created on the stack every time a block is entered and released on exit.

What information must be kept in the environment to manage a stack-based environment? As with the fully static environment of FORTRAN, an activation is necessary to allocate space for local variables, temporary space, and a return pointer. However, several additional pieces of information are required. First, a pointer to the current activation must be kept, since each procedure has no fixed location for its activation record, but the location of its activation record may vary as execution proceeds. This pointer to the current activation must be kept in a fixed location, usually a register, and it is called the environment pointer or ep, since it points to the current environment.

The second piece of information required in a stack-based environment is a pointer to the activation record of the block from which the current activation was entered. In the case of a procedure call, this is the activation of the caller. This piece of information is necessary because, when the current activation is exited, the current activation record needs to be removed (i.e., popped) from the stack of activation records. This means that the ep must be restored to point to the previous activation record, a task that can be accomplished only if the old ep, which pointed to the previous activation record, is retained in the new activation record. This stored pointer to the previous activation record is called the control link, since it points to the activation record of the block from which control passed to the current block and to which control will return. Sometimes this control link is called the dynamic link.

A simple example is the following program, in C syntax:

```
void p(void)
{ ... }
void q(void)
{ ...
    p(0);
}
main()
{ q(0);
   ...
}
```

At the beginning of execution of the program, there is just an activation record for main and the ep points there (we ignore global data in this example). See Figure 10.8.

![](img/85124354cf8e5cf8b578cdba2a298d9b_467_0.png)

### Figure 10.8 The runtime environment after main begins executing

After the call to q, an activation record for q has been added to the stack, the ep now points to the activation record of q, and q has stored the old ep as its control link. See Figure 10.9.

![](img/85124354cf8e5cf8b578cdba2a298d9b_467_1.png)

### Figure 10.9 The runtime environment after q begins executing

When p is called inside q, a new frame is added for p. Thus, after the call to p from within q, the activation stack looks as shown in Figure 10.10.

![](img/85124354cf8e5cf8b578cdba2a298d9b_467_2.png)

### Figure 10.10 The runtime environment after p is called within q

Now when p is exited, the activation record of p is returned to free memory, and the ep is restored from the control link of the activation record of p, so that it points to the activation record of q again. Similarly, when q is exited, the ep is restored to point to the original environment of the main program.

With this new requirement, the fields in each activation record need to contain the information in Figure 10.11.

![](img/85124354cf8e5cf8b578cdba2a298d9b_468_0.png)

### Figure 10.11 The component areas of an activation record with a control link

Consider now how the environment pointer can be used to find variable locations. Local variables are allocated in the current activation record, to which the ep points. Since the local variables are allocated as prescribed by the declarations of the block, and these declarations are static, each time the block is entered, the same kinds of variables are allocated in the same order. Thus, each variable can be allocated the same position in the activation record relative to the beginning of the record. This position is called the **offset** of the local variable. Each local variable can be found using its fixed offset from the location to which the ep points.

Consider the following additions to our previous example:

```
int x;
void p( int y )
{
    int i = x;
    char c;
    ...
}
```

"More precisely, recursive calls are permitted in Fortran 77, but each new call overwrites the data of all previous calls, so recursion does not work. Procedures with this property are sometimes called **non-reentrant**.

```
void q ( int a )
{
    int x;
    ...
    p(1);
}

main()
{
    q(2);
    return 0;
}
```

Any activation record of p will have a format like that in Figure 10.12. Each time p is called, the parameter y and the local variables i and c will be found in the same place relative to the beginning of the activation record.

![](img/85124354cf8e5cf8b578cdba2a298d9b_469_0.png)

### Figure 10.12 An activation record of p showing the offsets of the parameter and temporary variables.

Now consider the case of nonlocal references, such as the reference to x in p indicated in the foregoing code. How is x found? Fortunately, in C as in FORTRAN, procedures cannot be nested, so all nonlocal references outside a procedure are actually global and are allocated statically. Thus, additional structures to represent closures are not required in the activation stack. Any nonlocal reference is found in the global area and can actually be resolved prior to execution.

However, many languages, including Pascal, Ada, and Modula-2, do permit nested procedures. With nested procedures, nonlocal references to local variables are permissible in a surrounding procedure scope. For example, see the following Ada code:
