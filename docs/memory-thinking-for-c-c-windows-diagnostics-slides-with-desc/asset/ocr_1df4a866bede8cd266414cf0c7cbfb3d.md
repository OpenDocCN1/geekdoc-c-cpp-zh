The disassembly shows that we return the underlying function object:

```
mov edx,0C8h
lea rcx,[rsp+70h]
call getFunc
mov qword ptr [rsp+0B8h],rax
mov edx,10h
mov rcx,qword ptr [rsp+0B8h]
call 'getFunc':'?2'::<lambda_1>::operator()
...
getFunc:
mov dword ptr [rsp+10h],edx
mov qword ptr [rsp+8],rcx
sub rsp,28h
lea rdx,[rsp+38h]
mov rcx,qword ptr [rsp+30h]
call 'getFunc':'?2'::<lambda_1>::<lambda_1>
mov rax,qword ptr [rsp+30h]
add rsp,28h
ret
```