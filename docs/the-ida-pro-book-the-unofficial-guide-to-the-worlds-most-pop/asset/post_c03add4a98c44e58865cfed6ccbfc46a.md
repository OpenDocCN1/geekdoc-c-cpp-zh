
OpenRCE describing HyperUnpackMe2,$^{36}$ Rolf Rolles’ approach was to fully comprehend the virtual machine in order to build a processor module capable of disassembling its byte code. The processor module then allowed him to disassemble the byte code embedded within the challenge binary. A minor limitation to this approach is that it allows you to view either the x86 code within HyperUnpackme2 (using IDA’s x86 module) or the virtual machine code (using Rolle’s processor module) but not both at the same time. This obligates you to create two different databases, each using a different processor module. An alternative approach takes advantage of the ability to customize existing processor modules (see “Customizing Existing Processors” on page 407) through the use of plug-ins, effectively allowing you to extend an instruction set to include all of the instructions of an embedded virtual machine. Applying this approach to HyperUnpackMe2 allows us to view x86 code and virtual machine code together in a single database, as shown in the following listing:

```
Thehyper:01013B2F            ; h_pop_1             R9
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
Thehyper:01013B55 sub_1013B55 proc near         ; DATA XREF: Thehyper:0103AF7A70
Thehyper:01013B55
Thehyper:01013B55 var_8         = dword ptr -8
Thehyper:01013B55 var_4         = dword ptr -4
Thehyper:01013B55 arg_0         = dword ptr 8
Thehyper:01013B55 arg_4         = dword ptr 0Ch
Thehyper:01013B55
Thehyper:01013B55 ; push             ebp
Thehyper:01013B56             mov             ebp, esp
Thehyper:01013B58             sub             esp, 8
Thehyper:01013B58             mov             eax, [ebp+arg_0]
Thehyper:01013B5E             mov             [esp+8+var_8], eax
Thehyper:01013B61             mov             [esp+8+var_4], 0
Thehyper:01013B69             push            4
Thehyper:01013B6B             push            1000h
```

> 36. See “Defeating HyperUnpackMe2 With an IDA Processor Module” at http://www.openrce.org/article/full_view/28.

Here, the code beginning at ❶ is disassembled as HyperUnpackMe2 byte code, while the code that follows at ❷ is displayed as x86 code.

The ability to simultaneously display native code and byte code has been anticipated by Hex-Rays, which introduced custom datatypes and formats in IDA 5.7. Custom data formats are useful when IDA’s built-in formatting options fail to meet your needs. New formatting capabilities are registered by specifying (using a script or plug-in) a menu name for your format and a function to perform the formatting. Once you select a custom format for a data item, IDA will invoke your formatting function each time it needs to display that data item. Custom datatypes are useful when IDA’s built-in datatypes are not expressive enough to represent the data that you encounter in a particular binary. Custom datatypes, like custom formats, are registered using a script or a plug-in. The Hex-Rays example registers a custom data type to designate virtual machine byte code and displays each byte code as an instruction by using a custom data format. A drawback to this approach is that it requires you to locate every virtual machine instruction and explicitly change its data type. Using a custom processor extension, designating a single value as a virtual machine instruction automatically leads to the discovery of every reachable instruction, because IDA drives the disassembly process and the processor extension discovers new reachable instructions via its custom_emu implementation.

## Summary

Obfuscated programs are the rule rather than the exception when it comes to malware these days. Any attempts to study the internal operations of a malware sample are almost certain to require some type of de-obfuscation. Whether you take a debugger-assisted, dynamic approach to de-obfuscation or whether you prefer not to run potentially malicious code and instead use scripts or emulation to de-obfuscate your binaries, the ultimate goal is to produce a de-obfuscated binary that can be fully disassembled and properly analyzed. In most cases, this final analysis will be performed using a tool such as IDA. Given this ultimate goal (of using IDA for analysis), it makes some sense to attempt to use IDA from start to finish. The techniques presented in this chapter are intended to demonstrate that IDA is capable of far more than generating disassembly listings. In Chapter 25 we will revisit obfuscated code and take a look at how IDA’s debugging features may be leveraged as a de-obfuscation tool as well.

## 22 VULNERABILITY ANALYSIS

![](img/a98e6704ce72da5cb46ef4ee9cbdae9a_500_0.png)

Before we get too far into this chapter, we need to make one thing clear: IDA is not a vulnerability discovery tool. There, we said it; what a relief! IDA seems to have attained mystical qualities in some people's minds. All too often people seem to have the impression that merely opening a binary with IDA will reveal all the secrets of the universe, that the behavior of a piece of malware will be fully explained to them in comments automatically generated by IDA, that vulnerabilities will be highlighted in red, and that IDA will automatically generate exploit code if you right-click while standing on one foot in some obscure Easter egg-activation sequence.

While IDA is certainly a very capable tool, without a clever user sitting at the keyboard (and perhaps a handy collection of scripts and plug-ins), it is really only a disassembler/debugger. As a static-analysis tool, it can only facilitate your attempts to locate software vulnerabilities. Ultimately, it is up to your skills and how you apply them as to whether IDA makes your search for vulnerabilities easier. Based on our experience, IDA is not the optimal tool for locating new vulnerabilities,1 but when used in conjunction with a debugger, it is one of the best tools available for assisting in exploit development once a vulnerability has been discovered.

Over the past several years, IDA has taken on a new role in discovering existing vulnerabilities. Initially, it may seem unusual to search for known vulnerabilities until we stop to consider exactly what is known about these vulnerabilities and exactly who knows it. In the closed-source, binary-only software world, vendors frequently release software patches without disclosing exactly what has been patched and why. By performing differential analysis between new patched versions of a piece of software and old unpatched versions of the same software, it is possible to isolate the areas that have changed within a binary. Under the assumption that these changes were made for a reason, such differential-analysis techniques actually help to shine a spotlight on what were formerly vulnerable code sequences. With the search thus narrowed, anyone with the requisite skills can develop an exploit for use against unpatched systems. In fact, given Microsoft’s well-known Patch Tuesday cycle of publishing updates, large numbers of security researchers prepare to sit down and do just that once every month.

Considering that entire books exist on the topic,2 there is no way that we can do justice to vulnerability analysis in a single chapter in a book dedicated to IDA. What we will do is assume that the reader is familiar with some of the basic concepts of software vulnerabilities, such as buffer overflows, and discuss some of the ways that IDA may be used to hunt down, analyze, and ultimately develop exploits for those vulnerabilities.

### Discovering New Vulnerabilities with IDA

Vulnerability researchers take many different approaches to discovering new vulnerabilities in software. When source code is available, it may be possible to utilize any of a growing number of automated source code–auditing tools to highlight potential problem areas within a program. In many cases, such automated tools will only point out the low-hanging fruit, while discovery of deeper vulnerabilities may require extensive manual auditing.

Tools for performing automated auditing of binaries offer many of the same reporting capabilities offered by automated source-auditing tools. A clear advantage of automated binary analysis is that no access to the application source code is required. Therefore, it is possible to perform automated analysis of closed-source, binary-only programs. Veracode3 is an example of a company that offers a subscription-based service in which users may submit binary files for analysis by Veracode’s proprietary binary-analysis tools. While there is no guarantee that such tools can find any or all vulnerabilities within

1. In general, far more vulnerabilities are discovered through fuzz testing than through static analysis.
2. For example, see Jon Erickson’s *Hacking: The Art of Exploitation*, 2nd Edition (http://nostarch.com/hacking2.htm).
3. See http://www.veracode.com/.
