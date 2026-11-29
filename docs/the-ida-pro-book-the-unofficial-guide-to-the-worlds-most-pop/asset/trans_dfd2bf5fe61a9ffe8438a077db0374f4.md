

```c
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
```

此处展示了一个编译后的 switch 语句示例，该语句将 switch 变量与连续的 case 1 到 12 进行匹配：

```asm
.text:00401155    mov    edx, [ebp+arg_0]
.text:00401158    cmp    edx, 0Ch        ; switch 13 cases
.text:0040115B    ja     loc_4011F1      ; default
.text:00401161    jmp    ds:off_401168[edx*4] ; switch jump
.text:00401161 ; --------------------------------------------------------------------------
❶ .text:00401168 off_401168 dd offset loc_4011A1 ; DATA XREF: sub_401150+11↑r
❷ .text:00401168    dd offset loc_40119C ; jump table for switch statement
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
```

此示例是使用 Borland 命令行编译器编译的，IDA 对此有很好的理解。IDA 在分析阶段插入的注释表明，IDA 清楚地理解这是一个 switch 语句。在这个例子中，我们注意到 IDA 识别了代码中的 switch 测试 **①**、跳转表 **②** 以及按值区分的各个 case **③**。关于使用跳转表来解析 switch case 的一个旁注是，前一个示例中的表包含 13 个条目，而 switch 语句已知只测试 case 1 到 12。在这种情况下，编译器选择为 case 0 包含一个条目，而不是将 0 视为特殊情况。case 0 **①** 的目标地址与 1 到 12 范围之外的其他所有值 **②** 的目标地址相同。最后关于实现的说明涉及对 switch 变量执行的测试的性质。对于不太熟悉 x86 指令集的读者，测试 **①** 以及随之而来的跳转指令的作用范围仅限于排除大于 12 的值，而没有考虑到负值。如果确实存在这种情况，可能会造成灾难性后果，因为使用负索引访问跳转表可能会导致不可预知的后果。幸运的是，`ja`（向上跳转）指令将比较视为针对无符号值的操作：因此，-1 (0xffffffff) 将被视为 4294967295，这远大于 12，因此被排除在跳转表索引的有效范围之外。使用 Microsoft Visual C++ 编译同一源代码生成的反汇编列表如下所示：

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

在将此代码与 Borland 编译器生成的代码进行比较时，有几个明显的差异。一个明显的区别是，跳转表被重新定位到包含 switch 语句的函数之后的空间（而不是像 Borland 代码那样嵌入在函数内部）。除了提供代码和数据更清晰的分离外，以这种方式重新定位跳转表对程序的行为几乎没有影响。尽管代码布局不同，IDA 仍然能够注释 switch 语句的关键特征，包括 case 的数量以及与每个 case 关联的代码块。

switch 语句的一些实现细节包括：switch 变量（本例中为 var_8）被减一 ❶，以将有效值范围移至 0 到 11 ❷，从而允许直接使用该变量作为跳转表 ❸ 的索引，而无需为未使用的 case 0 创建占位槽。因此，跳转表中的第一个条目（或零索引条目）❹ 实际上指向 switch case 1 的代码。

以下由 gcc 生成的代码完成了我们对 switch 语句比较的总结：

```
.text:004011FA                 cmp     [ebp+arg_0], 0Ch ; switch 13 cases
.text:004011FE                 ja      loc_40129D      ; jumptable 00401210 case 0
.text:00401204                 mov     eax, [ebp+var_0]
.text:00401207                 shl     eax, 2
.text:0040120A                 mov     eax, ds:off_402010[eax]
.text:00401210                 jmp     eax             ; switch jump
.text:00401212
.text:00401212 loc_401212:                             ; DATA XREF:
.data:off_402010 o
.text:00401212                 mov     eax, [ebp+arg_4] ; jumptable 00401210 case 1
... ; REMAINDER OF .text SECTION EXCLUDED FOR BREVITY
❺ .data:00402010 off_402010 dd offset loc_401290    ; DATA XREF: sub_4011ED+0↑r
.data:00402010                 dd offset loc_401212    ; jump table for switch statement
.data:00402010                 dd offset loc_40121D
.data:00402010                 dd offset loc_401225
.data:00402010                 dd offset loc_40122D
.data:00402010                 dd offset loc_40123C
.data:00402010                 dd offset loc_401248
.data:00402010                 dd offset loc_40125A
.data:00402010                 dd offset loc_401265
.data:00402010                 dd offset loc_401270
.data:00402010                 dd offset loc_40127B
.data:00402010                 dd offset loc_401287
.data:00402010                 dd offset loc_401293
```

这段代码与 Borland 代码有一些相似之处，可以通过与 12 的比较 ❻、包含 13 个条目的跳转表 ❼ 以及在跳转表的 case 0 槽中使用指向 default case 的指针 ❽ 看出。与 Borland 代码一样，case 1 处理程序的地址 ❾ 可以在跳转表的索引 1 处找到。gcc 代码与前面示例之间的显著差异包括执行跳转的不同风格 ❿ 以及跳转表存储在二进制的只读数据 (.rdata) 节中，这在与 switch 语句相关的代码和实现 switch 语句所需的数据之间提供了逻辑上的分离。与其他两个示例一样，IDA 能够定位并注释 switch 语句的关键元素。

我们在这里提出的一个观点是，将源代码编译为汇编没有唯一的正确方式。熟悉特定编译器生成的代码，绝不代表你能够识别使用完全不同的编译器（甚至是同一编译器家族的不同版本）编译的高级结构。更重要的是，不要仅仅因为 IDA 没有添加相应的注释就假设某段代码不是 switch 语句。和 IDA 一样，你对某些编译器的输出比其他编译器的输出更熟悉。不要完全依赖 IDA 的分析能力来识别常用的代码和数据结构，而应该始终准备好利用你自己的技能——你对给定汇编语言的熟悉程度、你对编译器的知识以及你的研究能力——来正确解释反汇编结果。

## RTTI 实现

在第 8 章中，我们讨论了 C++ 运行时类型识别 (RTTI) 以及编译器实现 RTTI 的方式没有标准这一事实。在二进制文件中自动识别 RTTI 相关结构是 IDA 功能因编译器而异的另一个领域。不出所料，IDA 在此领域的功能对于使用 Borland 编译器编译的二进制文件最强。对自动识别 Microsoft RTTI 数据结构感兴趣的读者，可以尝试 Igor Skochinsky 在 The IDA Palace^3 提供的 IDC 脚本，或者 Sirmabus 的 Class Informer 插件^4，我们将在第 23 章中进一步讨论。

理解特定编译器如何为 C++ 类嵌入类型信息的一种简单策略是编写一个使用包含虚函数的类的基本程序。编译程序后，你可以将生成的可执行文件加载到 IDA 中，并搜索包含程序中使用的类名的字符串实例。无论使用哪个编译器来构建二进制文件，RTTI 数据结构都有一个共同点：它们都包含一个指向包含其所表示类名称的字符串的指针。使用数据交叉引用，应该能够定位到这样一个字符串的指针，从而定位候选的 RTTI 数据结构。最后一步是将候选 RTTI 结构链接回相关类的 vtable，最好通过从候选 RTTI 结构向后跟踪数据交叉引用来实现，直到到达函数指针表（即 vtable）为止。

3. 参见 http://old.idapalace.net/idc/fmt_rtti.zip。

4. 参见 http://www.openrce.org/blog/view/Sirmabus。

