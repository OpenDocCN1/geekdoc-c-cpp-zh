# Accessing Parameters and Local Variables

# Accessing DWORD parameter

```
mov eax, [ebp+0x8]
add eax, 0x1
```

# Accessing a pointer to a DWORD value

```
lea eax, [ebp+0x8]
mov eax, [eax]
add eax, 0x1
```

# Accessing a local DWORD value

```
mov eax, [ebp-0x8]
add eax, 0x1
```

# Accessing a pointer to a DWORD local variable

```
lea eax, [ebp-0x8]
mov eax, [eax]
add eax, 0x1
```