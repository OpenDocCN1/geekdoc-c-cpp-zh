```
mov rdi, rsp
mov rcx,4
mov eax,0CCCCCCCCh
rep, stos dword ptr [rdi]
mov dword ptr [rsp],
mov dword ptr [rsp+4],1
```

```
push rdi
```

```
sub rsp, 10h
```

10h =
16 bytes
4 dwords
2 qwords

![](bbox=[0.22, 0.18, 0.85, 0.47])

# Picture x64.10.5