This example was compiled using the Borland command-line compiler, which IDA well understands. The comments, which IDA inserted during the analysis phase, demonstrate that IDA has a clear understanding that this is a switch statement. In this example we note that IDA recognizes the switch test **①**, the jump table **②**, and individual cases by value **③** within the code. As a side note on the use of jump tables to resolve switch cases, note that the table in the previous example contains 13 entries, while the switch statement is known to test cases 1 through 12 only. In this case, the compiler elected to include an entry for case 0 rather than treating 0 as a special case. The destination for case 0 **①** is the same as the destination for every other value outside the range of 1 to 12 **②**. A final implementation note concerns the nature of the test performed on the switch variable. For readers less familiar with the x86 instruction set, the test **①** and the associated jump in the succeeding line have scope only to exclude values larger than 12 while failing to account for negative values. If true, this could be disastrous, as using a negative index into the jump table might lead to unintended consequences. Fortunately, the ja (jump above) instruction treats comparisons as if they were performed on unsigned values: thus, -1 (0xffffff) would be seen as 4294967295, which is much larger than 12 and therefore excluded from the valid range for indexing the jump table. The same source code compiled using Microsoft Visual C++ results in the disassembly listing shown here:

```
.text:00401305    mov     ecx, [ebp+var_8]
.text:00401308    **①**sub     ecx, 1
.text:0040130B    mov     [ebp+var_8], ecx
.text:0040130E    cmp     [ebp+var_8], **②**00h ; switch 12 cases
.text:004013E2    ja      loc_40146E ; jump table 004013EB default case
.text:004013E8    mov     edx, [ebp+var_8]
.text:004013EB    jmp     ds:off_401478[edx*4] ; switch jump
.text:004013F2
**③** .text:004013F2 loc_4013F2: ; DATA XREF:
.text:off_40147870
.text:004013F2    mov     eax, [ebp+arg_4] ; jump table 004013EB **④**case 0
... ; REMAINDER OF FUNCTION EXCLUDED FOR BREVITY
.text:00401477    retn
.text:00401477 sub_0041380 endp
.text:00401477 ; ------------------------------------------------------------------
**⑤** .text:00401478 off_401478 dd offset **③**loc_4013F2 ; DATA XREF: sub_0041380:3B+1r
.text:00401478 dd offset loc_4013FA ; jump table for switch statement
.text:00401478 dd offset loc_401400
.text:00401478 dd offset loc_401415
.text:00401478 dd offset loc_401420
.text:00401478 dd offset loc_401428
.text:00401478 dd offset loc_401436
.text:00401478 dd offset loc_401441
.text:00401478 dd offset loc_40144C
.text:00401478 dd offset loc_401458
.text:00401478 dd offset loc_401464
```