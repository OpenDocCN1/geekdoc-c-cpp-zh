

- 9. 使用 **Manipulate** 和 **CountryData** 创建一个交互模型，允许用户选择亚洲的一个国家以查看其对应的国旗。

- 10. 使用 **GenomeLookup** 查找基因序列 "GGGTATAGGGTATAGAT" 出现的染色体。

## 第 22 章
在 Mathematica 中使用 Wolfram|Alpha 数据

### 简介

前几章已概述如何通过自由形式输入从 Wolfram 知识库中查询数据，以及如何使用正式的策划数据命令从海量可用数据中提取精确结果。第三种查询数据的方法是使用 WolframAlpha 命令。

当正式的策划数据命令尚不存在时，可以使用 WolframAlpha 命令来访问数据，并且它还以可用于即时计算的结构化形式提供数据。与自由形式输入和命名的策划数据命令一样，WolframAlpha 命令需要互联网连接才能工作。

### WolframAlpha 命令

WolframAlpha 函数的最简单语法是接受一个字符串参数，该字符串表示所需的查询。WolframAlpha 函数返回的结果与在 Wolfram|Alpha 网站上出现的结果相同。因此，如果给出一般查询，结果可能包含大量信息。特定查询可能返回单个结果，并且还可能显示各种相关结果。以下是一般查询的示例。

```
WolframAlpha["caffeine"]
```

假设 "caffeine" 是一种化学化合物 | 或者改用单词或电影

输入解释：caffeine

- 化学名称和公式 »
- 结构图 »

3D 结构：

![](img/60910083cb2403a38f4aea323205abb9_384_0.png)

- 基本属性 »
- 疏水性和渗透性属性 »
- 基本药物属性 »
- 固体属性（在 STP 下）»
- 热力学属性 »
- 化学标识符 »
- NFPA 标签 »
- 安全属性 »
- 毒性属性 »

可以向命令提供第二个参数，以控制输出的所需形式或获取更具体的信息。例如，通过将 "PodIDs" 作为参数传递来了解特定查询返回哪些 pod，即可检查特定 pod 的数据。

```
WolframAlpha["caffeine", "PodIDs"]
```

```
{Input, ChemicalNames:Formulas:ChemicalData,
StructureDiagramPod:ChemicalData, 3DStructure:ChemicalData,
Basic:ChemicalData, HydrophobicityPermeabilityProperties:ChemicalData,
DrugNamesProperties:ChemicalData,
SolidProperties:ChemicalData, Thermodynamics:ChemicalData,
ChemicalIdentifiers:ChemicalData, NFPALabel:ChemicalData,
SafetyProperties:ChemicalData, ToxicityProperties:ChemicalData}
```

```
WolframAlpha["caffeine", {"StructureDiagramPod:ChemicalData"}]
```

```
{{{StructureDiagramPod:ChemicalData, 0, Title},
{{StructureDiagramPod:ChemicalData, 0, Scanner},
{{StructureDiagramPod:ChemicalData, 0, ID},
{{StructureDiagramPod:ChemicalData, 0, Position},
{{StructureDiagramPod:ChemicalData, 1, Cell},
{{StructureDiagramPod:ChemicalData, 1, Content},
{{StructureDiagramPod:ChemicalData, 1, Image},
{{StructureDiagramPod:ChemicalData, 1, DataFormats}}}
```

一旦达到最低级别，就可以从特定 pod 中检索特定数据。

```
WolframAlpha["caffeine", {{"StructureDiagramPod:ChemicalData", 1}, "Image"}]
```

![](img/60910083cb2403a38f4aea323205abb9_385_0.png)

使用 ChemicalData 等正式策划数据命令时，函数参数需要大写。然而，WolframAlpha 命令接受自由形式输入，因此可以接受类似 "caffeine" 的参数，甚至可以接受一定程度的拼写错误。

使用 WolframAlpha 命令指定 pod ID 和内容描述符是从 Wolfram|Alpha 结果中提取信息的最精确方法，但还有其他一些方法可以访问数据。例如，自由形式输入查询通常会返回可以通过点击橙色加号图标来展开的结果。

```
population of Illinois
EntityValue[ [Illinois, United States (administrative division)] , population ]
```

```
输入解释：
EntityValue[ [Illinois, United States (administrative division)] , population ]
Illinois 人口
```

结果：
12,880,580 人（2014 年）

![](img/60910083cb2403a38f4aea323205abb9_386_0.png)

- 人口 »
- 比较 »
- 12,880,580 人

虽然可以使用 **WolframAlpha** 命令从任何 pod 中提取数据，但右键单击 pod 会弹出一个上下文菜单，允许以多种方式复制数据；数据的形式取决于 pod 中显示的信息类型。例如，右键单击人口的时间序列图可将数据作为时间序列数据复制，然后可将其粘贴到其他命令中。

![](img/60910083cb2403a38f4aea323205abb9_387_0.png)

![](img/60910083cb2403a38f4aea323205abb9_387_1.png)

右键单击 Wolfram|Alpha 结果时显示的另一个有用功能是“粘贴输入为”菜单。从此菜单项中选择“子 pod 内容”将粘贴可用于检索该数据的 WolframAlpha 命令语法。

![](img/60910083cb2403a38f4aea323205abb9_388_0.png)

“粘贴输入为”菜单中的另一个选项是“格式化 pod”，它将粘贴 WolframAlpha 命令以调用完整结果列表中显示的格式化 pod 的独立版本。格式化 pod 保持其交互功能，例如在鼠标悬停在一组时间序列数据上时可能显示的交互式跟踪器。

```
WolframAlpha["population of Illinois", {{"History:Population:USStateData", 1}, "Content"}]
```

![](img/60910083cb2403a38f4aea323205abb9_389_0.png)

（1810 年至 2015 年）（以百万人为单位）

文本字符串 "population of Illinois" 的工作方式与自由形式输入相同，因此不需要大写即可检索结果。

右键单击 Wolfram|Alpha 输出提供了一种简便的方法，以编程方式构造 WolframAlpha 命令来访问特定结果。一旦确定了使用 WolframAlpha 命令检索特定数据所需的语法，就可以轻松修改它以捕获相关数据。使用刚才讨论的相同伊利诺伊州人口示例和方法，可以轻松找到直接获取最新人口数据的 WolframAlpha 命令。

```
WolframAlpha["population of Illinois (US state)", {{"Result", 1}, "NumberData"}]
```

1.286 × 10⁷

可以修改相同的命令以查找密苏里州的人口。

```
WolframAlpha["population of Missouri (US state)", {{"Result", 1}, "NumberData"}]
```

6.084 × 10⁶

下一步可能是对其余美国州运行此命令。与其手动输入每个州名，不如从 Wolfram|Alpha 查询数据并将其分配给变量。

![](img/60910083cb2403a38f4aea323205abb9_390_0.png)

{Arizona, California, Georgia, Indiana, Montana, Ohio, Virginia, Kansas, Massachusetts, Nebraska, Oklahoma, Alaska, South Dakota, Hawaii, Alabama, Arkansas, Colorado, Connecticut, Delaware, Florida, Idaho, Illinois, Iowa, Kentucky, Louisiana, Maine, Maryland, Michigan, Minnesota, Mississippi, Missouri, Nevada, New Hampshire, New Jersey, New Mexico, New York, North Carolina, North Dakota, Oregon, Pennsylvania, Rhode Island, South Carolina, Tennessee, Texas, Utah, Vermont, Washington, West Virginia, Wisconsin, Wyoming}

```
states = {"Arizona", "California", "Georgia", "Indiana", "Montana", "Ohio",
"Virginia", "Kansas", "Massachusetts", "Nebraska", "Oklahoma", "Alaska",
"South Dakota", "Hawaii", "Alabama", "Arkansas", "Colorado", "Connecticut",
"Delaware", "Florida", "Idaho", "Illinois", "Iowa", "Kentucky", "Louisiana",
"Maine", "Maryland", "Michigan", "Minnesota", "Mississippi", "Missouri",
"Nevada", "New Hampshire", "New Jersey", "New Mexico", "New York",
"North Carolina", "North Dakota", "Oregon", "Pennsylvania", "Rhode Island",
"South Carolina", "Tennessee", "Texas", "Utah", "Vermont", "Washington",
"West Virginia", "Wisconsin", "Wyoming"};
```

