

void sort(int inArray[], int inSize)
{
    // Start at position 1 and examine each element.
    for (int i = 1; i < inSize; i++) {
        int element = inArray[i];

        // j marks position in the sorted part of the array.
        int j = i - 1;

        // As long as the current slot in the sorted array is higher than
        // the element, shift the slot over and move backwards.
        while (j >= 0 && inArray[j] > element) {
            inArray[j+1] = inArray[j];
            j--;
        }

        // At this point the current position in the sorted array
        // is not greater than the element, so this is its new position.
        inArray[j+1] = element;
    }
}

新代码无疑更加冗长，但对于不熟悉排序算法的读者来说，加上注释后他们更有可能理解它。在一些组织中，内联注释不被看好。在这种情况下，编写干净的代码并在函数顶部添加良好的注释变得至关重要。

## 传递元信息的注释

使用注释的另一个原因是提供高于代码本身层级的信息。这些元信息提供了关于代码创建的细节，而不涉及其行为的具体细节。例如，您的组织可能希望跟踪每个方法的原始作者。您还可以使用元信息来引用外部文档或参考其他代码。

以下示例展示了几个元信息实例，包括文件的作者、创建日期以及它所针对的特定功能。它还包含表达元数据的内联注释，例如与某行代码对应的错误编号，以及日后重新审视代码中可能问题的提醒。

```
/*
 * Author: marcg
 * Date: 110412
 * Feature: PRD version 3, Feature 5.10
 */
int saveRecord(Record& rec)
{
    if (!DatabaseOpen()) {
        throw DatabaseNotOpenedException();
    }

    int id = getDB()->saveRecord(rec);
    if (id == -1) return -1; // Added to address bug #142 - jsmith 110428
    rec.setId(id);

    // TODO: What if setId() throws an exception? - akshayr 110501

    return id;
}
```

变更日志也可以包含在每个文件的开头。以下展示了此类变更日志的一个可能示例。

| 日期 | 变更 |
|------|--------|
| 110413 | REQ #005: <marcg> 如果值大于 32767，则不要归一化到最大值。 |
| 110417 | REQ #006: <marcg> 使用 nullptr 代替 NULL。 |
| ... | ... |

但是，当您使用第 23 章讨论的源代码控制方案时，这可能不是必需的。每种源代码控制方案（例如 CVS）都支持签入注释。您应该分别签入每个变更请求。例如，如果您需要在一个文件中实现两个变更请求，则应签出文件，实现第一个变更请求，并在适当的变更日志注释中签入文件。只有之后，您才能再次签出文件并处理第二个变更请求。如果您想同时处理两个变更请求，可以对源文件进行分支，在一个分支上开始处理第一个变更请求，在第二个分支上处理第二个变更请求。实现完成后，您可以将两个分支合并回主干，并为每个分支添加适当的变更日志注释。使用此方法，您不需要手动在每个文件开头保存变更日志。

很容易在注释上过度使用。一个好的方法是与您的团队讨论哪些类型的注释最有用，并制定一项政策。例如，如果团队中的一名成员使用 "TODO" 注释来表示仍需工作的代码，但其他人都不知道这一约定，那么需要修改的代码可能会被忽略。

> 如果您的团队决定使用元信息注释，请确保大家都包含相同的信息，否则您的文件将不一致。

## 注释风格

每个组织对代码注释都有不同的方法。在某些环境中，会强制规定特定的风格，以使代码具有统一的文档标准。在其他时候，注释的数量和风格由程序员自行决定。以下示例展示了几种注释代码的方法。

### 注释每一行

避免缺乏文档的一种方法是强迫自己过度记录，为每一行代码添加注释。为代码的每一行添加注释应该能确保您编写的每一行都有特定的理由。但实际上，大规模地进行如此密集的注释是不可扩展的、混乱的且乏味的。例如，请考虑以下无用的注释。

```
int result;
result = doodd.getResult();     // Declare an integer to hold the result.
// Get the doodd's result.
if (result % 2 == 0) {     // If the result mod 2 is 0 ...
    logError();             // then log an error,
} else {
    logSuccess();
}
return result;
```

此代码中的注释将每一行都表述为易读的英文故事的一部分。如果假设读者至少具备基本的 C++ 技能，这完全是无用的。这些注释没有为代码添加任何额外信息。具体来说，请看这一行：

```
if (result % 2 == 0) {    // If the result mod 2 is 0 ...
```

注释只是对代码的英文翻译。它没有说明程序员为什么对结果使用值为 2 的取模运算符。更好的注释应该是：

```
if (result % 2 == 0) {    // If the result is even ...
```

修改后的注释，虽然对大多数程序员来说仍然很明显，但为代码提供了额外信息。结果被 2 取模，是因为代码需要检查结果是否为偶数。

尽管倾向于冗长和多余，但在代码否则难以理解的情况下，密集的注释可能很有用。以下代码也为每一行添加了注释，但这些注释实际上很有帮助。

```
// Call the calculate method with the default values.
result = dooddad.calculate(getDefaultStart(), getDefaultEnd(), getDefaultOffset());
// To determine success or failure, we need to bitwise AND the result with
// the processor-specific mask (see "Doodad API v1.6", page 201).
result &= getProcessorMask();
// Store the result value based on the "Marigold Formula."
// (see "Doodad API v1.6", page 136)
setDearField(result + MarigoldOffset) / MarigoldConstant) + MarigoldConstant);
```

这段代码脱离了上下文，但注释能让您很好地了解每一行的作用。没有它们，涉及 & 的计算和神秘的“Marigold 公式”将难以解读。

> 为代码的每一行添加注释通常行不通，但如果代码足够复杂以至于需要这样做，请不要仅仅将代码翻译成英文：要解释真正发生了什么。

### 前缀注释

您的团队可能决定在所有源文件开头添加一个标准注释。这是记录程序和特定文件重要信息的绝佳机会。您可能希望在每个文件顶部记录的信息示例包括以下内容。

- 最后修改日期
- 原始作者
- 如前所述的变更日志
- 文件所针对的功能 ID
- 版权信息
- 文件/类的简要描述
- 未完成的功能
- 已知错误

您的开发环境可能允许您创建一个模板，自动使用前缀注释开始新文件。某些源代码控制系统（如 Concurrent Versions System (CVS)）甚至可以通过填充元数据来提供帮助。例如，如果您的注释包含字符串 $Id$，CVS 会自动展开注释以包含作者、文件名、修订版本和日期。

前缀注释的示例如下所示：

```
/*
 * $Id: Watermelon.cpp, v 1.6 2004/03/10 12:52:33 klep Exp $
 *
 * Implements the basic functionality of a watermelon. All units are expressed
 * in terms of seeds per cubic centimeter. Watermelon theory is based on the
 * white paper * Algorithms for Watermelon Processing."
 *
 * The following code is (c) copyright 2011, FruitSoft, Inc. ALL RIGHTS RESERVED
 */
```

### 固定格式注释

以可被外部文档生成器解析的标准格式编写注释是一种日益流行的编程实践。在 Java 语言中，程序员可以编写标准格式的注释，使名为 JavaDoc 的工具能够自动为项目创建超链接文档。对于 C++，一个名为 Doxygen（可在 www.doxygen.org 获取）的免费工具会解析注释，以自动构建 HTML 文档、类图、UNIX 手册页和其他有用文档。Doxygen 甚至能识别和解析 C++ 程序中的 JavaDoc 风格注释。以下代码展示了 Doxygen 识别的 JavaDoc 风格注释。

```
/**
 * Implements the basic functionality of a watermelon
 * TODO: Implement updated algorithms!
 */
class Watermelon
{
    public:
    /**
     * @param initialSeeds The starting number of seeds
     */
    Watermelon(int initialSeeds);
    /**
     * Computes the seed ratio, using the Marigold algorithm.
     * @param slowCalc Whether or not to use long (slow) calculations
     * @return The marigold ratio
     */
    double calcSeedRatio(bool slowCalc);
};
```

