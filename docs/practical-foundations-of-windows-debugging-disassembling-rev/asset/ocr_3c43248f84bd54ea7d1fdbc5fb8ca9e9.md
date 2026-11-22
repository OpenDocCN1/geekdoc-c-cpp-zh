Here is a pseudo-code for CALL instructions and some examples adopted from Intel manuals:

```
; Format and arguments:
CALL r/mem32
; Pseudo-code:
PUSH (EIP)
EIP := DEST
; Examples:
CALL EAX
CALL [EAX]
```

Here is a pseudo-code for RET instruction adopted from Intel manuals:

```
; Format:
RET
; Pseudo-code:
EIP := POP()
```