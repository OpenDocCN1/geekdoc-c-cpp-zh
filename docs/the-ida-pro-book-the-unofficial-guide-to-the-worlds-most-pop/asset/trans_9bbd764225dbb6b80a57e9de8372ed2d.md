
```c
};
char specflag1, specflag2, specflag3, specflag4;
};
```

配置操作数时，首先要将操作数的 type 字段设置为 ua.hpp 中定义的某个枚举 optype_t 常量。操作数的类型描述了操作数数据的来源或目的地。换句话说，type 字段大致描述了用于访问操作数的寻址方式。操作数类型的示例包括 o_reg，表示操作数是寄存器的内容；o_mem，表示操作数是编译时已知的内存地址；以及 o_imm，表示操作数是包含在指令中的立即数数据。

dtype 字段指定操作数数据的大小。该字段应设置为 ua.hpp 中指定的某个 dt_xxx 值。示例值包括用于 8 位数据的 dt_byte、用于 16 位数据的 dt_word，以及用于 32 位数据的 dt_dword。

以下 x86 指令演示了部分主要操作数数据类型与常用操作数之间的对应关系：

```asm
mov eax, 0x31337      ; o_reg(dt_dword), o_imm(dt_dword)
push word ptr [ebp - 12] ; o_displ(dt_word)
mov [0x8049130], bl   ; o_mem(dt_byte), o_reg(dt_byte)
movzx eax, ax         ; o_reg(dt_dword), o_reg(dt_dword)
ret                   ; o_void(dt_void)
```

op_t 内各种联合体的使用方式由 type 字段的值决定。例如，当操作数类型为 o_imm 时，立即数数据值应存储到 value 字段中；当操作数类型为 o_reg 时，寄存器编号（来自枚举的寄存器常量集合）应存储到 reg 字段中。有关指令每个部分存储位置的完整细节都包含在 ua.hpp 中。

请注意，op_t 内的任何字段都未描述操作数是被用作数据的源还是目的地。事实上，确定这些事情并不是分析器的工作。指令名称数组中指定的规范标志会在处理器的后续阶段用于准确确定操作数的使用方式。

insn_t 类和 op_t 类中的若干字段被描述为*处理器相关*，这意味着你可以将这些字段用于任何你希望的目的。这些字段通常用于存储无法整齐地放入这些类中其他字段的信息。处理器相关字段也是向处理器后续阶段传递信息的便捷机制，从而使这些阶段无需复制分析器的工作。

在涵盖了分析器的所有基本规则之后，我们可以尝试为 Python 字节码构建一个最小分析器。Python 字节码非常简单直观。Python 操作码长度为 1 字节。小于 90 的操作码没有操作数，而大于或等于 90 的操作码各自有一个 2 字节的操作数。我们的基本分析器如下所示：

```c
#define HAVE_ARGUMENT 90
int idaapi py_an(void) {
    cmd.itype = ua_next_byte();        //opcodes ARE itypes for us (updates cmd.size)
    if (cmd.itype > _PYTHON_LAST) return 0;   //invalid instruction
    if (instructions[cmd.itype].name == NULL) return 0; //invalid instruction
    if (cmd.itype < HAVE_ARGUMENT) {  //no operands
        cmd.Op1.type = o_void;        //Op1 is a macro for Operand[0] (see ua.hpp)
        cmd.Op1.dtype = dt_void;
    }
    else {     //instruction must have two bytes worth of operand data
        if (flags[cmd.itype] & (HAS_JREL | HAS_JABS)) {
            cmd.Op1.type = o_near;   //operand refers to a code location
        }
        else {
            cmd.Op1.type = o_mem;     //operand refers to memory (sort of)
        }
        cmd.Op1.offs = 1;    //operand offset is 1 byte into instruction
        cmd.Op1.dtype = dt_dword;   //No sizes in python so we just pick something

        cmd.Op1.value = ua_next_word(); //fetch the operand word (updates cmd.size)
        cmd.auxpref = flags[cmd.itype];   //save flags for later stages

        if (flags[cmd.itype] & HAS_JREL) {
            //compute relative jump target
            cmd.Op1.addr = cmd.ea + cmd.size + cmd.Op1.value;
        }
        else if (flags[cmd.itype] & HAS_JABS) {
            cmd.Op1.addr = cmd.Op1.value;  //save Absolute address
        }
        else if (flags[cmd.itype] & HAS_CALL) {
            //target of call is on the stack in Python, the operand indicates
            //how many arguments are on the stack, save these for later stages
            cmd.Op1.specflag1 = cmd.Op1.value & 0xFF;      //positional params
            cmd.Op1.specflag2 = (cmd.Op1.value >> 8) & 0xFF;  //keyword parms
        }
    }
    return cmd.size;
}
```

对于 Python 处理器模块，我们选择创建一个额外的标志数组，每条指令对应一个标志，用于补充（并在某些情况下复制）每条指令的规范特征。HAS_JREL、HAS_JABS 和 HAS_CALL 标志是为我们的 flags 数组而定义的。我们分别使用这些标志来指示指令操作数表示相对跳转偏移、绝对跳转目标还是函数调用栈的描述。如果不深入 Python 解释器的运作细节，很难解释分析阶段的每一个细节，因此我们在此以及通过前面代码中的注释来总结分析器，同时记住分析器的任务是剖析单条指令：

- 1. 分析器从指令流中获取下一个指令字节，并确定该字节是否为有效的 Python 操作码。
- 2. 如果指令没有操作数，cmd.Operand[0]（cmd.Op1）会被初始化为 o_void。
- 3. 如果命令有一个操作数，cmd.Operand[0] 会被初始化以反映操作数的类型。若干处理器特定字段用于将信息传递给处理器模块的后续阶段。
- 4. 指令的长度会返回给调用者。

更复杂的指令集几乎必然需要更复杂的分析器阶段。不过，总体而言，任何分析器的行为都可以概括如下：

- 1. 从指令流中读取足够的字节，以确定指令是否有效，并将指令映射到枚举的指令类型常量之一，随后将其保存在 cmd.itype 中。此操作通常使用一个大型 switch 语句来对指令操作码进行分类。
- 2. 读取任何额外字节，以正确确定指令所需的操作数数量、这些操作数所使用的寻址方式，以及每个操作数的各个组成部分（寄存器和立即数数据）。这些数据用于填充 cmd.Operands 数组的元素。此操作可以提取到一个单独的操作数解码函数中。
- 3. 返回指令及其操作数的总长度。

严格来说，一旦一条指令被剖析，IDA 就拥有足够的信息来生成该指令的汇编语言表示。为了生成交叉引用、支持递归下降过程并监视程序栈指针的行为，IDA 必须获取有关每条指令行为的额外细节。这是 IDA 处理器模块中模拟器阶段的任务。

## 模拟器

分析器阶段关注的是单条指令的结构，而模拟器阶段关注的是单条指令的行为。在 IDA 的示例处理器模块中，模拟器通常由名为 emu 的函数（你可以随意命名）在名为 emu.cpp 的文件中实现。与 ana 函数一样，此函数的原型非常简单，如下所示：

```cpp
int idaapi emu(void); //emulate one instruction
```

根据 idp.hpp，emu 函数应当返回被模拟的指令的长度；然而，大多数示例模拟器似乎都返回 1。

你必须用指向你的模拟器函数的指针来初始化 LPH 对象的 u_emu 成员。当 emu 被调用时，cmd 已由分析器初始化。模拟器的主要目的是根据 cmd 所描述的指令行为创建代码和数据交叉引用。模拟器还负责跟踪栈指针的任何变化，并根据观察到的对函数栈帧的访问来创建局部变量。与分析器不同，模拟器可以修改数据库。

确定一条指令是否会导致创建任何交叉引用，通常是通过检查该指令的规范特征以及该指令操作数的 type 字段来完成的。下面给出一个非常基本的模拟器函数，用于指令最多可带有两个操作数的指令集；它代表了 SDK 示例中的许多情况：

```cpp
void TouchArg(op_t &op, int isRead); //Processor author writes this

int idaapi emu() {
  ulong feature = cmd.get_canon_feature(); //get the instruction's CF_xxx flags

  if (feature & CF_USE1) TouchArg(cmd.Op1, 1);
  if (feature & CF_USE2) TouchArg(cmd.Op2, 1);

  if (feature & CF_CHG1) TouchArg(cmd.Op1, 0);
  if (feature & CF_CHG2) TouchArg(cmd.Op2, 0);

  if ((feature & CF_STOP) == 0) { //instruction doesn't stop
    //add code cross ref to next sequential instruction
    ua_add_cref(0, cmd.ea + cmd.size, fl_F);
  }
  return 1;
}
```

对于每个指令操作数，前面的函数都会检查指令的规范特征，以确定是否应生成某种交叉引用。在此示例中，名为 TouchArg 的函数会检查单个操作数，以确定应生成哪种类型的交叉引用，并处理生成正确交叉引用的细节。当从你的模拟器生成交叉引用时，你应该使用
