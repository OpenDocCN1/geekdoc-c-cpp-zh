# Chapter x86.10: Frame Pointer and Local Variables

# Stack Usage

In addition to storage for return addresses of CALL instructions, stack is used to pass parameters to functions and store local variables. The stack is also used to save and restore values held in registers when we want to preserve them during some computation or across function calls. For example, suppose we want to do a multiplication but at the same time we have other valuable data in register EAX and EDX. The multiplication result will overwrite EAX and EDX values, and to avoid that, we temporarily put their values on stack:

```
mov eax, 10
mov edx, 20
...
...
... ; now we want to preserve EAX and EDX
push eax
push edx
imul edx
mov dword ptr [result], eax
pop edx ; pop in reverse order
pop eax ; stack is LIFO
```