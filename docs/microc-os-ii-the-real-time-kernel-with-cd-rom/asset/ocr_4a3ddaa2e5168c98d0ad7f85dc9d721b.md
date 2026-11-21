# Example 2
(Intel 80x86, real mode, large model)

```
ISRx    PROC    FAR
            PUSHA                   ; Save interrupted task's context
            PUSH    ES
            PUSH    DS
;
            MOV     AX, SEG(_OSIntNesting)  ; Reload DS
            MOV     DS, AX
;
            INC     BYTE PTR _OSIntNesting  ; Notify uC/OS-II of start of ISR
            .
            .
            .
            POP     DS                ; Restore processor registers
            POP     ES
            POPA
            IRET                      ; Return from interrupt
*
    ISRx    ENDP
```