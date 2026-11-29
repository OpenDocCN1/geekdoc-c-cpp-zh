
values 在设备是更通用系列的特定实例的情况下很有用。在构建过程中使用其他值，可以从最具体到最不具体的设备驱动程序进行匹配。正式来说，根据 Zephyr 的绑定语法，compatible 属性的类型为 string-array。

label 属性是根据 Zephyr 的设备驱动模型定义的设备名称。其值可以传递给函数 device_get_binding() 以检索相应的驱动级别 struct device* 指针。然后可以将此指针传递给与设备交互时应用程序代码中使用的正确驱动程序 API。例如，调用 device_get_binding("I2C_0") 应该返回指向设备结构体的指针，该指针可以传递给 I2C API 函数，例如 i2c_transfer()。生成的 C 头文件将包含一个宏，该宏展开为此字符串。

reg devicetree 节点属性保存用于寻址设备的信息。该值特定于设备（它取决于 compatible 属性）。reg 属性本身是一系列 (address, length) 对。每对称为“寄存器块”。例如，对于通过内存映射 I/O 寄存器访问的设备（如 i2c@40003000），地址通常是该设备的 I/O 寄存器空间基地址，长度是寄存器占用的字节数。

对于 I2C 设备（例如 apds9960@39 及其同类设备），地址是 I2C 总线上的从地址。对于 SPI 设备，地址是片选线编号，在这种情况下，没有长度值。

devicetree status 属性是一个字符串，用于描述节点是否启用。根据 devicetree 规范，此属性允许的值为 “okay”、“disabled”、“reserved”、“fail” 和 “fail-sss”。在 Zephyr 中，仅使用值 “okay” 和 “disabled”。在 Zephyr 中，如果节点的 status 属性为 “okay” 或未定义（即，它不存在于 devicetree 源中），则该节点被视为启用。状态为 "disabled" 的节点被明确禁用。与物理设备对应的 devicetree 节点必须启用，以便在 Zephyr 驱动模型中分配和初始化相应的 struct device。

interrupts 属性包含设备生成的中断信息，编码为一个或多个中断说明符的数组。每个中断说明符包含若干个单元，中断说明符中的每个单元都可以命名。

下表总结了属性值类型及其在 devicetree 源中的表示方式。

| 属性类型 | 写法 | 示例 |
|---|---|---|
| string | 双引号括起来 | a-string = "hello, world!"; |
| int | 夹在尖括号（< 和 >）之间 | an-int = <1>; |
| boolean | 为 true 时不带值（为 false 时使用 /delete-property/） | my-true-boolean; |
| array | 夹在尖括号（< 和 >）之间，用空格分隔 | foo = <0xdeadbeef 1234 0>; |
| uint8-array | 十六进制且不带前导 0x，夹在方括号（[ 和 ]）之间 | a-byte-array = [00 01 ab]; |
| string-array | 用逗号分隔 | a-string-array = "string one", "string two", "string three"; |
| phandle | 夹在尖括号（< 和 >）之间 | a-phandle = <&mynode>; |
| phandles | 夹在尖括号（< 和 >）之间，用空格分隔 | some-phandles = <&mynode0 &mynode1 &mynode2>; |
| phandle-array | 夹在尖括号（< 和 >）之间，用空格分隔 | a-phandle-array = <&mynode0 1 2>, <&mynode1 3 4>; |

在 Zephyr devicetree 中，可以使用别名或 chosen 节点来指定节点，而无需使用其完整路径。/aliases 和 /chosen 节点不引用实际硬件设备——它们用于指定 devicetree 中的其他节点。

/chosen 节点的属性可用于配置系统或子系统范围的值。以下示例代码片段说明了这一点，其中 my-uart 是路径 /soc/serial@12340000 的节点的别名。

使用其节点标签 uart0，可以将该节点设置为 chosen zephyr,console 的值，如图 9-8 的 devicetree 片段所示。

```
/dts-v1/;
/ {
    chosen {
        zephyr,console = &uart0;
    };
    aliases {
        my-uart = &uart0;
    };
    soc {
        uart0: serial@12340000 {
            ...
        };
    };
};
```

**Figure 9-8.** 说明 chosen 和 aliases 用法的 devicetree 片段

## Devicetree 处理

Devicetree 处理相当复杂，此处仅给出大纲。它通常涉及多个输入文件并生成多个输出文件。

devicetree 输入文件有四种类型，即源文件（.dts 文件扩展名）、包含文件（.dtsi 文件扩展名）、覆盖层（.overlay 文件扩展名）和绑定文件（.yaml 文件扩展名）。在 Zephyr 仓库的开发板中，特定的 devicetree 文件位于由以下模式描述的目录中：boards/<ARCH>/<BOARD>/<BOARD>.dts、dts/common/skeleton.dtsi、dts/<ARCH>/.../<SOC>.dtsi 和 dts/bindings/.../binding.yaml。

通常，受支持的开发板具有一个描述其硬件的 BOARD.dts 文件，该文件包含一个或多个 .dtsi 文件（例如描述 Zephyr 运行所在的 CPU 或片上系统的 .dtsi 文件），而这些文件又可能包含其他 .dtsi 文件。BOARD.dts 文件还描述开发板的特定硬件。

Zephyr 文档 [4] 中提供的图 9-9 概述了 devicetree 处理过程。

![](img/d57cdf0231fa18401eb26c3ffefbcaf5_469_0.png)

Figure 9-9. devicetree 处理过程的示意大纲

Devicetree 处理的核心是 dts/common 目录，其中包含 skeleton.dtsi，这是一个用于定义完整 devicetree 的最小包含文件。特定于架构的子目录（dts/<ARCH>）包含扩展 skeleton.dtsi 的 CPU 或 SoC 的 .dtsi 文件。C 预处理器会在所有 devicetree 文件上运行以展开宏引用。包含通常通过 #include <filename> 指令进行。DTS 还支持 /include/ "<filename>" 语法。可以使用覆盖层来扩展或修改 board.dts 文件。覆盖层也是一个 DTS 文件，用于将基础 devicetree 适应特定目标目的。

Zephyr 应用程序可以出于各种目的使用覆盖层，例如启用默认禁用的外设，或为特定于应用程序的目的在目标开发板上选择传感器。通过将 devicetree 与 Kconfig 结合使用，可以在不修改应用程序源代码的情况下重新配置内核和设备驱动程序。覆盖层还可用于设置连接到开发板或套件的扩展板。

Zephyr 构建系统会自动从某些定义位置获取覆盖层文件。还可以通过 DTC_OVERLAY_FILE CMake 变量显式指定要包含的覆盖层列表。构建系统通过串联 BOARD.dts 和 .overlay 文件来组合它们。覆盖层最后添加。此过程使用 DTS 语法，允许合并 devicetree 中节点的重叠定义。

Devicetree 绑定是 YAML 文件。其目的是描述可被视为有效的 devicetree 源、包含文件和覆盖层的内容。构建系统使用 Devicetree 绑定来生成 C 宏，这些宏随后可用于设备驱动程序和应用程序代码中。

处理 devicetree 及相关文件的大部分工作由 Python 脚本完成。scripts/dts/ 目录和 scripts/dts/python-devicetree 目录包含用于在 devicetree 处理过程中从输入文件创建输出文件的库和脚本。这些库和脚本包括 dtlib.py（一个低级 DTS 解析库）；edtlib.py（构建在 dtlib 之上的库，使用绑定来解释属性并提供 devicetree 的更高级别视图）；以及 gen_defines.py（使用 edtlib 从 devicetree 和绑定生成 C 预处理器宏）。如果安装了标准 dtc（devicetree 编译器）工具，可以在最终 devicetree 上运行它以捕获错误或警告。

Zephyr 应用程序构建过程中 devicetree 处理生成的输出文件在应用程序的构建目录中创建。这些文件包括不打算直接使用，而是要从 C/C++ 代码访问的头文件。相关头文件是 devicetree_unfixed.h 和 device_fixups.h，它们通过 devicetree.h 开头处的 #include 语句包含。devicetree.h 是 Zephyr 发行版源代码的一部分，位于 zephyr/include/zephyr/devicetree.h。

从前面的概述可以看出，作为 Zephyr 应用程序构建过程一部分的 devicetree 构建和编译相当复杂，涉及使用一些“强大且非平凡”的 Python 脚本。从“大局”来看，这种方法的优势在于灵活性、API 一致性、代码复用性和可移植性。

## Devicetree 绑定

Devicetree 绑定通过声明节点内容必须满足的要求以及关于节点内容的语义信息，提供更详细的硬件描述。在构建过程的配置阶段，构建系统尝试将 devicetree 中的每个节点与绑定文件匹配。绑定文件中的信息既用于验证节点的内容，也用于生成用于在应用程序中处理该节点的宏的过程。
