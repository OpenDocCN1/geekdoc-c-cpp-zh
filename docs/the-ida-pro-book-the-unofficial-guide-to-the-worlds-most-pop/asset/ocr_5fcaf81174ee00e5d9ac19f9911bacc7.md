OpenRCE describing HyperUnpackMe2,$^{36}$ Rolf Rolles’ approach was to fully comprehend the virtual machine in order to build a processor module capable of disassembling its byte code. The processor module then allowed him to disassemble the byte code embedded within the challenge binary. A minor limitation to this approach is that it allows you to view either the x86 code within HyperUnpackme2 (using IDA’s x86 module) or the virtual machine code (using Rolle’s processor module) but not both at the same time. This obligates you to create two different databases, each using a different processor module. An alternative approach takes advantage of the ability to customize existing processor modules (see “Customizing Existing Processors” on page 407) through the use of plug-ins, effectively allowing you to extend an instruction set to include all of the instructions of an embedded virtual machine. Applying this approach to HyperUnpackMe2 allows us to view x86 code and virtual machine code together in a single database, as shown in the following listing:

```
Thehyper:01013B2F            ○h_pop_1             R9
Thehyper:01013B32              h_pop_1             R7
Thehyper:01013B35              h_pop_1             R5
Thehyper:01013B38              h_mov_1             SP, R2
Thehyper:01013B3C              h_sub_1             SP, 0Ch
Thehyper:01013B44              h_pop_1             R2
Thehyper:01013B47              h_pop_1             R1
Thehyper:01013B4A              h_ztn               OCh
Thehyper:01013B4A sub_1013949 endp
Thehyper:01013B4A
Thehyper:01013B4A ; -------------------------
Thehyper:01013B4D             dd 24242424h
Thehyper:01013B51             dd 0A9442850h        ; TAG VALUE
Thehyper:01013B55
Thehyper:01013B55 ; ======SUBROUTINE==========
Thehyper:01013B55
Thehyper:01013B55 ; Attributes: bp-based frame
Thehyper:01013B55
Thehyper:01013B55 sub_1013B55 proc near         ; DATA XREF: Thehyper:0103AF7A7o
Thehyper:01013B55
Thehyper:01013B55 var_8         = dword ptr -8
Thehyper:01013B55 var_4         = dword ptr -4
Thehyper:01013B55 arg_0         = dword ptr 8
Thehyper:01013B55 arg_4         = dword ptr 0Ch
Thehyper:01013B55
Thehyper:01013B55 ○push             ebp
Thehyper:01013B56             mov             ebp, esp
Thehyper:01013B58             sub             esp, 8
Thehyper:01013B58             mov             eax, [ebp+arg_0]
Thehyper:01013B5E             mov             [esp+8+var_8], eax
Thehyper:01013B61             mov             [esp+8+var_4], 0
Thehyper:01013B69             push            4
Thehyper:01013B6B             push            1000h
```

> 36. See “Defeating HyperUnpackMe2 With an IDA Processor Module” at http://www.openrce.org/ article/full_view/28.