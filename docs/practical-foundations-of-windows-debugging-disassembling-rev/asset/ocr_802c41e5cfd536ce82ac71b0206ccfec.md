# Passing Parameters

# Local variable address

```
[ebp - XXX]
```

# Function parameter address

```
[ebp + XXX]
```

Useful mnemonic: first push parameters (+, up) then use local variables (-, down).

# Static/global variable address (or string constant)

```
push 0x427034
```

# Local variable vs. local variable address

```
mov reg,[ebp-XXX]
push reg ; local variable
...
call func
```

```
lea reg,[ebp-XXX]
push reg ; local variable address
...
call func
```