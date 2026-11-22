# Adding Numbers Using Pointers

Now we look at the next pseudo-code statement:

```
[rbx] := [rbx] + [rax]
```

Recall that [rax] and [rbx] mean contents of memory cells whose addresses (locations) are stored in RAX and RBX CPU registers. The statement above is equivalent to the following C or C++ language expression where “*” operator means to get memory contents pointed to by pa or pb pointer (also called pointer dereference):

```
*pb = *pb + *pa;
```

In assembly language we use the instruction ADD for ‘+’ operator but we cannot use both memory addresses in one step instruction:

```
add [rbx], [rax]
```

We can only use one memory reference, and therefore, we need to employ another register as a temporary variable:

```
register := [rax]
[rbx] := [rbx] + register
```

In assembly language we write this sequence of instructions:

```
mov eax, dword ptr [rax]
add dword ptr [rbx], eax
```

In WinDbg disassembly output we see these instructions indeed:

```
00000001`4000102a mov eax, dword ptr [rax]
00000001`4000102c add dword ptr [rbx], eax
```