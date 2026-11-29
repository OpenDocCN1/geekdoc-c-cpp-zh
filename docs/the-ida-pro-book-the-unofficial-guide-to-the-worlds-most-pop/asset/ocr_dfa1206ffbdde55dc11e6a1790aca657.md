local variables have been allocated. Thus, there is no standard location within a stack frame for the storage of saved registers.

Once EBP has been saved, it can be changed to point to the current stack location. This is accomplished by the *mov* instruction at ❶, which copies the current value of the stack pointer into EBP. Finally, as in the non-EBP-based stack frame, space for local variables is allocated at ❷. The resulting stack frame layout is shown in Figure 6-4.

| Variable | Offset |
|---|---|
| z | [ebp-76] |
| y | [ebp-72] |
| buffer | [ebp-68] |
| x | [ebp-4] |
| saved ebp | [ebp] |
| saved eip | [ebp+4] |
| a | [ebp+8] |
| b | [ebp+12] |
| c | [ebp+16] |

*Annotations:* `esp → z`; `ebp → saved ebp`; braces: local variables (z–x), saved register(s) (saved ebp–saved eip), parameters (a–c).

Figure 6-4: An EBP-based stack frame

With a dedicated frame pointer, all variable offsets are computed relative to the frame pointer register. It is most often (though not necessarily) the case that positive offsets are used to access function parameters, while negative offsets are required to access local variables. With a dedicated frame pointer in use, the stack pointer may be freely changed without affecting the offset to any variables within the frame. The call to function *bar* can now be implemented as follows:

```
```asm
❶ push dword [ebp-72]    ; push y
push dword [ebp-76]    ; push z
call bar
add esp, 8             ; cdecl requires caller to clear parameters
```
```

The fact that the stack pointer has changed following the push at ❶ has no effect on the access to local variable *z* in the succeeding push.

Finally, the use of a frame pointer necessitates a slightly different epilogue once the function completes, as the caller’s frame pointer must be restored prior to returning. Local variables must be cleared from the stack before the old value of the frame pointer can be retrieved, but this is made easy by the