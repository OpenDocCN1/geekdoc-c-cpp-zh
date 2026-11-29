

## 绑定和总线控制器节点

当节点是总线控制器时，在绑定中使用 bus: 来指定总线类型。例如，SoC 上 SPI 外设的绑定将写为

```
compatible: "manufacturer,spi-peripheral"
```

```
bus: spi
```

绑定中存在 bus 键会告诉构建系统，任何匹配此绑定的节点的子节点都对应出现在此类总线上的设备。这会影响 on-bus: 用于匹配子节点绑定的方式。当节点作为总线上的设备出现时，该节点的绑定中会使用 on-bus: 键来指定涉及的总线类型，例如，外部 SPI 的 on-bus: spi，或基于 I2C 的温度传感器的 on-bus: i2c。

在为连接到总线的节点查找绑定时，构建系统会检查父节点的绑定是否包含 bus: <总线类型>。如果是，则只会考虑具有匹配的 on-bus: <总线类型> 的绑定和没有显式 on-bus 键的绑定。

具有显式 on-bus: <总线类型> 的绑定会在没有显式 on-bus 的绑定之前被搜索。因此，同一设备可能根据其出现的总线而具有不同的绑定；例如，具有 compatible manufacturer,sensor 值的传感器设备可以通过 I2C 或 SPI 使用。这在下一个设备树片段代码片段中说明：

```
spi-bus@0 {
    /* ... some compatible with 'bus: spi', etc. ... */
    sensor@0 {
        compatible = "manufacturer,sensor";
        reg = <0>;
        /* ... */
    }
};
i2c-bus@0 {
    /* ... some compatible with 'bus: i2c', etc. .... */
    sensor@79 {
        compatible = "manufacturer,sensor";
        reg = <79>;
        /* ... */
    };
};
```

在此类场景中，可能存在两个单独的绑定文件来匹配这些单独的传感器节点，尽管它们具有相同的 compatible，例如：

```
# manufacturer,sensor-spi.yaml,
# which matches sensor@0 on the SPI bus:
compatible: "manufacturer,sensor"
on-bus: spi
# manufacturer,sensor-i2c.yaml,
# which matches sensor@79 on the I2C bus:
compatible: "manufacturer,sensor"
properties:
    uses-clock-stretching:
        type: boolean
        required: false
on-bus: i2c
```

只有 sensor@79 可以具有 uses-clock-stretching 属性。在为 sensor@0 查找绑定时，总线敏感逻辑会忽略文件 manufacturer,sensor-i2c.yaml。

## Phandle、Phandle-Array 类型属性和说明符单元格名称

在设备树术语中，phandle 值提供了一种引用设备树中另一个节点的方法。任何可被引用的节点都定义了一个带有唯一 <u32> 值的 phandle 属性，该数字用作 phandle 值类型属性的值。phandle-array 是逗号分隔的 p 值列表。例如，描述设备脉冲宽度调制值的 phandle-array 可以写成如下形式：

```
my-device {
	pwms = <&pwm0 1 2>, <&pwm3 4>;
};
```

在处理此类条目时，工具会去掉该属性名称的最后一个 s，得到 pwm。然后在每个 PWM 控制器节点 pwm0 和 pwm3 中查找 #pwm-cells 属性的值，如下所示：

```
pwm0: pwm@0 {
	compatible = "foo,pwm";
	#pwm-cells = <2>;
};

pwm3: pwm@3 {
	compatible = "bar,pwm";
	#pwm-cells = <1>;
};
```

属性值的 &pwm0 1 2 部分有两个单元格，1 和 2，与 #pwm-cells = <2> 匹配；因此这些单元格被视为 phandle 数组中与 pwm0 关联的说明符。同样，单元格 4 是与 pwm3 关联的说明符。

pwms 中说明符中的 PWM 单元数必须与相应的 #pwm-cells 值匹配，如前面的示例所示。如果不匹配，将引发错误。例如，以下节点将导致错误：

```
my-bad-device {
    /* wrong: 2 cells given in the specifier,
       but #pwm-cells is 1 in pwm3. */
    pwms = <&pwm3 5 6>;
};
```

每个 PWM 控制器的绑定也必须有一个 *-cells 键，其中实际文件中的 * 将被替换为某个特定字符串。在给出的 pwm 示例中，它将是 pwm-cells。正是它为每个说明符中的单元格提供名称。

以下 yaml 文件片段显示了可以编写的绑定类型：

```
# foo.pwm.yaml
compatible: "foo,pwm"
...
pwm-cells:
    - channel
    - period
```

```
# bar.pwm.yaml
compatible: "bar,pwm"
...
pwm-cells:
    - period
```

*-names（例如，pwm-names）属性也可以出现在节点上，从而为每个条目提供名称。这使得可以通过名称访问说明符中的单元格，例如，通过使用 DT_PWMS_CHANNEL_BY_NAME 等 API。由于其他属性名称是通过从属性名称中删除最后一个 s 来派生的，因此属性名称必须以 s 结尾，否则将引发错误。需要注意的一个特殊情况涉及 *-gpios 属性。在这里，类似 foo-gpios 的内容将解析为 gpio-cells 而不是 foo-gpio-cells。

对于 phandle-array 类型属性，这些属性支持通过 *-map 属性进行映射，例如 gpio-map。

## 包含 .yaml 绑定文件

常用的属性定义绑定可以通过使用 include: 键来包含其他文件而共享，其值可以是字符串或列表。例如，include: foo.yaml 会导致找到的任何名为 foo.yaml 的文件被包含到绑定中。包含的文件通过递归字典合并合并到绑定文件中。构建系统将检查生成的合并绑定是否格式正确。除一种情况外，如果一个键在绑定和绑定包含的文件中出现不同的值，则是错误。该例外情况是，当绑定对属性定义具有 required: true 而包含的文件具有 required: false 时。在这种情况下，required: true 将优先。这说明了绑定如何加强来自包含文件的要求。基于加强的模式是，例如，文件 base.yaml 包含许多常用属性的定义，并使用加强合并来使 base.yaml 中定义的属性成为强制性。

反之，要求的减弱是一种模式，其中绑定具有 required: false 而包含的文件具有 required: true。这是不允许的，并将导致错误。

可以通过指定文件列表来包含多个文件，使用以下语法之一：

```
include:
- foo.yaml
- bar.yaml
```

或语法 [ foo.yaml, bar.yaml ] 来包含，例如，文件 foo.yaml 和 bar.yaml。

在包含多个文件时，包含文件中属性上的任何重叠 required 键都将进行 OR 运算，以确保 required: true 始终会被尊重。

在映射元素中，可以有 property-allowlist 或 key，但不能同时有两者。既没有 property-allowlist 也没有 property-blocklist 的映射元素是有效的，并且意味着不会进行额外的过滤。

也可以在单个 include: 列表中混合字符串和映射，如下一个代码片段所示：

```
include:
- foo.yaml
- name: bar.yaml
property-blocklist:
- do-not-include-this-one
- or-this-one
```

也可以从子绑定中过滤，如下一个代码片段所示：

```
include:
- name: bar.yaml
child-binding:
property-allowlist:
- child-prop-to-allow
```

## 在 C 和 C++ 应用程序代码中访问设备树

Zephyr 设备树构建过程生成一个 C 头文件，其中所有必需的设备树数据都抽象在宏 API 框架之后。关于特定设备树节点的信息是通过使用相应的 C 宏获得的，该宏被称为该设备的节点标识符。从设备树到 struct device 定义的设备树构建过程有时被称为“设置设备的柴郡猫模型”[5]。这是基于刘易斯·卡罗尔《爱丽丝梦游仙境》的一个隐喻，其中一个角色柴郡猫逐渐消失，只留下它的微笑。简单地说，Zephyr 设置设备的方法涉及“摆弄设备树”然后“与构建系统搏斗”，以便在运行构建系统时，设备树“消失”，剩下的只有“设备”。

Zephyr 应用程序使用 API 要求驱动程序在实际硬件上执行实际工作。API 位于 C 头文件中，驱动程序位于 C 文件中。这在图 9-10 中以示意图形式显示。

![](img/d57cdf0231fa18401eb26c3ffefbcaf5_486_0.png)

图 9-10. C 头文件中的 API 和 .c 文件中的驱动程序

Zephyr 中的关键设备驱动程序抽象是，从设备角度来看，一切都是 struct device，特定类型的 struct device 对应特定类型的驱动程序。

应用程序将有一个 .conf Kconfig 文件来指定需要哪些驱动程序。对于受支持的开发板，Zephyr 源代码中将有一个基础设备树。此基础设备树可以修改为

