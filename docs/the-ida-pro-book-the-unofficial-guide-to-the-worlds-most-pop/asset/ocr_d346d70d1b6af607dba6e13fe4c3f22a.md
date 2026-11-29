```
~~~c
switch (value) {
    case 1:
        //code executed when value == 1
        break;
    case 2:
        //code executed when value == 2
        break;
    case 3:
        //code executed when value == 3
        break;
    case 4:
        //code executed when value == 4
        break;
    case 5:
        //code executed when value == 5
        break;
    case 6:
        //code executed when value == 6
        break;
}
~~~
```

A compiled example of a switch statement that matches the switch variable against the consecutive cases 1 through 12 is shown here:

```
~~~asm
.text:00401155    mov    edx, [ebp+arg_0]
.text:00401158    cmp    edx, 0Ch        ; switch 13 cases
.text:0040115B    ja     loc_4011F1      ; default
.text:00401161    jmp    ds:off_401168[edx*4] ; switch jump
.text:00401161 ; --------------------------------------------------------------------------
❶ .text:00401168 off_401168 dd offset loc_4011A1 ; DATA XREF: sub_401150+11↑r
❷ .text:00401168    dd offset loc_4019C ; jump table for switch statement
.text:00401168    dd offset loc_4011A6
.text:00401168    dd offset loc_4011AB
.text:00401168    dd offset loc_4011B3
.text:00401168    dd offset loc_4011BB
.text:00401168    dd offset loc_4011C3
.text:00401168    dd offset loc_4011CB
.text:00401168    dd offset loc_4011D3
.text:00401168    dd offset loc_4011DB
.text:00401168    dd offset loc_4011E3
.text:00401168    dd offset loc_4011EB
.text:0040119C ; --------------------------------------------------------------------------
.text:0040119C loc_40119C:                            ; CODE XREF: sub_401150+11↑j
.text:0040119C                                         ; DATA XREF: sub_401150:off_401168↑o
❸ .text:0040119C    mov    eax, [ebp+arg_4] ; jumptable 00401161 case 1
~~~
```