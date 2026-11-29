# Commenting in IDA

Another useful feature in IDA is the ability to embed comments in your databases. Comments are a particularly useful way to leave notes for yourself regarding your progress as you analyze a program. In particular, comments are helpful for describing sequences of assembly language instructions in a higher-level fashion. For example, you might opt to write comments using C language statements to summarize the behavior of a particular function. On subsequent analysis of the function, the comments would serve to refresh your memory faster than reanalyzing the assembly language statements.

IDA offers several styles of comments, each suited for a different purpose. Comments may be associated with any line of the disassembly listing using options available from Edit ▸ Comments. Hotkeys or context menus offer alternate access to IDA's commenting features. To help you understand IDA's commenting features, we refer to the following disassembly of the function bar:

```
```
.text:00401050 ; ===================== S U B R O U T I N E =====================
.text:00401050
.text:00401050 ❶ void bar(int j, int k);
.text:00401050 ; Attributes: bp-based frame
.text:00401050
.text:00401050 ❷bar proc near                 ; CODE XREF: demo_stackframe+2A,p
.text:00401050
.text:00401050 arg_0           = dword ptr  8
.text:00401050 arg_4           = dword ptr  0Ch
.text:00401050
.text:00401050                 push    ebp
.text:00401051                 mov     ebp, esp
.text:00401053                 sub     esp, 8
.text:00401056 ❸The next three lines test j < k
.text:00401056                 mov     eax, [ebp+arg_0]
.text:00401059                 cmp     eax, [ebp+arg_4]
.text:0040105C                 jge     short loc_40106C ❹ ; Repeating comments get echoed at referencing locations
.text:0040105E                 mov     [esp], offset aTheSecondParam ❺ ; "The second parameter is larger"
.text:00401065                 call    printf
.text:0040106A                 jmp     short locret_40108E ❻ ; jump to the end of the function
.text:0040106C ; ---------------------------------------------------------------------------
.text:0040106C loc_40106C:                             ; CODE XREF: bar+C-j
.text:0040106C                 mov     eax, [ebp+arg_0] ❼ ; Repeating comments get echoed at referencing locations
.text:0040106F                 cmp     eax, [ebp+arg_4]
.text:00401072                 jle     short loc_401082
.text:00401074                 mov     [esp], offset aTheFirstParam ❽ ; "The first parameter is larger"
.text:0040107B                 call    printf
.text:00401080                 jmp     short locret_40108E
.text:00401082 ; ---------------------------------------------------------------------------
.text:00401082
.text:00401082 loc_401082:                             ; CODE XREF: bar+22-j
.text:00401082                 mov     [esp], offset aTheParametersA ❾ ; "the parameters are equal"
.text:00401089                 call    printf
.text:0040108E locret_40108E:
```
```