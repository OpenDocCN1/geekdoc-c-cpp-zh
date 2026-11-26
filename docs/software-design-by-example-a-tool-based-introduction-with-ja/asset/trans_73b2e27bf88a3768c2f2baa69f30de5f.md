

![](img/ef0b32257c91306664f4afb70f15ec6f_86_0.png)

图 6.5：JavaScript 如何使用带标记的数据结构存储对象。

行主序版本所需的时间几乎是列主序版本的十倍；我们认为主要是标签的冗余打印造成的，就像标签的冗余存储导致行主序占用更多内存一样。

如果该诊断正确，那么行主序存储的打包版本应该更快。我们只需保存一次列标题，然后将数据值复制到数组的数组中并保存它：

```
const asPackedJson = (table) => {
  const temp = {}
  temp.keys = Object.keys(table[0])
  temp.values = table.map(row => temp.keys.map(k => row[k]))
  return JSON.stringify(temp)
}
```

```
nRows: 10000
nCols: 30
packedRowStringTime: 29659
packedRowStringSize: 2974084
```

这些结果表明，为存储更改布局比将现有数据结构转换为字符串更快。同样，我们认为这是因为复制数据所需的时间少于反复将标签转换为字符串，但列主序存储仍然是最佳方法。

## 6.4 二进制存储能提高性能吗？

让我们尝试另一种存储表格的策略。JavaScript 在带标记的数据结构中存储值：一些位定义值的类型，而其他位以类型相关的方式存储值本身（图 6.5）。

我们可以通过自己跟踪类型并仅存储表示值的位来节省空间。JavaScript 有一个 ArrayBuffer 类正是为此目的而设。它将我们想要的任何值存储为一组位；然后我们通过一个视图来访问这些位，该视图将数据呈现为特定类型，例如 Boolean（每个值一个字节）或 number（每个数字 64 位）。如图 6.6 所示，我们可以在单个 ArrayBuffer 中混合不同类型的数据，但由我们自己跟踪哪些字节属于哪些值。

要存储列主序表格，我们将用以下内容填充一个 ArrayBuffer：

- 1. 两个整数，存储表格的大小（行数和列数）。
- 2. 一个由换行符连接的列标签字符串。（我们使用换行符作为分隔符，因为我们假设列标签中不包含换行符。）
- 3. 数字本身。

![](img/ef0b32257c91306664f4afb70f15ec6f_87_0.png)

图 6.6：将对象值作为带查找信息的位存储。

```
const asBinary = (table) => {
  const labels = Object.keys(table)
  const nCols = labels.length
  const nRows = table[labels[0]].length
  const dimensions = new Uint32Array(nCols, nRows)

  const allLabels = labels.join('\n')
  const encoder = new TextEncoder()
  const encodedLabels = encoder.encode(allLabels)

  const dataSize = sizeof(0) * nCols * nRows
  const totalSize =
    dimensions.byteLength + encodedLabels.byteLength + dataSize

  const buffer = new ArrayBuffer(totalSize)
  const result = new Uint8Array(buffer)
  result.set(dimensions, 0)
  result.set(encodedLabels, dimensions.byteLength)

  let current = dimensions.byteLength + encodedLabels.byteLength
  labels.forEach((label) => {
    const temp = new Float64Array(table[label])
    result.set(temp, current)
    current += temp.byteLength
  })

  return result
}
```

```
nRows: 10000
nCols: 30
packedColBinaryTime: 6074
packedColBinarySize: 24000268
```

打包数据表可以节省时间，因为复制位比将数字转换为字符更快，但它节省的空间没有预期的那么多。原因是双精度数字长度为 8 字节，但由于我们在测试中选择了简单的整数值，它们只需 5 个字符（即 10 字节）即可表示。如果我们有“真实”数字，存储优势可能会更明显；再次强调，我们实验的结果取决于我们选择的测试用例。

## 工程

如果科学是使用实验方法来探索世界，那么工程就是使用实验方法来探索和改进人们构建的事物。优秀的软件设计师不断收集和分析数据，以找出某个网站设计是否比另一个更好 [Kohavi2020] 或提高 CPU 的性能 [Patterson2017]；像这样的几个简单实验有时可以节省数周或数月的工作。

## 6.5 练习

### 不同的过滤行为

如果在过滤时保留 1% 的行而不是三分之一，我们关于哪种存储格式更好的决定会如何改变？如果保留 90% 的行呢？

### 按字符串过滤

修改 filter 和 select 的比较，使其适用于包含字符串列而不是数字列的表格，并查看这如何改变性能。为了测试，使用字符 A-Z 创建随机的 4 字母字符串，然后按以下条件过滤：

- 精确匹配，
- 以特定字符开头的字符串，以及
- 包含特定字符的字符串。

### 连接性能

连接根据匹配的键合并两个表的数据。例如，如果两个表为：

| 键 | 左 |
|-----|------|
| A | a1 |
| B | b1 |
| C | c1 |

和：

| 键 | 右 |
|-----|-------|
| A | a2 |
| A | a3 |
| B | b2 |

那么连接结果为：

| 键 | 左 | 右 |
|-----|------|-------|
| A | a1 | a2 |
| A | a1 | a3 |
| B | b1 | b2 |

编写一个测试，比较基于匹配数字键连接两个表时行式与列式存储的性能。答案是否取决于匹配键的比例？

### 连接优化

连接两个表的最简单方法是使用双重循环查找匹配的键。另一种方法是为每个表构建索引，然后使用它来构建匹配。例如，假设表格为：

| 键 | 左 |
|-----|------|
| A | a1 |
| B | b1 |
| C | c1 |

和：

| 键 | 右 |
|-----|-------|
| A | a2 |
| A | a3 |
| B | b2 |

第一步是创建一个 Map，显示每个键在第一个表中的位置：

```
{A: [0], B: [1], C: [2]}
```

第二步是为第二个表创建类似的 Map：

```
{A: [0, 1], B: [2]}
```

然后我们可以遍历其中一个映射中的键，在第二个映射中查找值，并构建所有匹配项。

编写一个以这种方式连接两个表的函数。它比使用双重循环更快还是更慢？答案如何取决于键的数量和匹配的比例？

### 翻转存储

我们的测试表明，将行导向表存储为 JSON 比存储列导向表慢得多。编写一个测试，以确定将行导向表转换为列导向表然后保存后者是否比直接保存行导向表更快。

### 稀疏存储

稀疏矩阵是指大多数值为零的矩阵。与其存储所有值，不如程序可以使用映射来存储非零值，并使用查找函数对未显式存储的任何内容返回零：

```
def sparseMatrixGet(matrix, row, col) => {
  return matrix.contains(row, col)
    ? matrix.get(row, col)
    : 0
}
```

如果数据表中的大多数条目缺失，也可以使用相同的技术。编写一个函数来创建一个稀疏表，其中随机 5% 的值为非零，其余 95% 为零，然后比较此实现与行式和列式存储的 filter 和 select 的内存需求和性能。

### 加载时间

修改本节中的程序，以测量将数据表从 JSON 或二进制形式转换回数据结构所需的时间。

### 保存固定宽度字符串

为了提高性能，数据库通常存储固定宽度字符串，即将列中字符串的长度限制为某个固定大小，并填充比该大小短的字符串。

- 1. 编写一个函数，接受一个字符串数组和一个整数宽度，并创建一个包含填充到该宽度的字符串的 ArrayBuffer。如果任何字符串长于指定宽度，该函数应抛出异常。
- 2. 编写另一个函数，接受 ArrayBuffer 作为输入并返回一个字符串数组。该函数应删除填充，以便比固定宽度短的字符串恢复到其原始形式。

### 保存可变宽度字符串

固定宽度存储对于合同、小说和简历等大块文本效率低下，因为将每个文档填充到最长长度可能会浪费大量空间。以二进制方式存储这些内容的替代方法是将每个条目保存为 (长度, 文本) 对。

- 1. 编写一个函数，接受字符串列表作为输入并返回包含 (长度, 文本) 对的 ArrayBuffer。
- 2. 编写另一个函数，接受这样的 ArrayBuffer 并返回包含原始文本的数组。
- 3. 使用 Mocha 编写测试以确认您的函数工作正确。

