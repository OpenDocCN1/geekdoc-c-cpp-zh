

"--b" X "ab": pass
"a*" X "ab": pass
"a?" X "ba": pass
"a*" X "": pass
"a*" X "baac": pass
"ab+c" X "ac": pass
"ab+c" X "abc": pass
"ab+c" X "abbc": pass
"ab*c" X "abc": pass
"ab*c" X "ac": pass
"ab.cd" X "abcd": pass
"a(b|c)d" X "xabdy": pass
"a(b|c)d" X "xabady": pass

这个设计最重要的地方在于其可扩展性：如果我们想要添加其他类型的匹配，只需增加更多类即可。这种可扩展性源于缺乏集中式决策，而这又源于我们使用多态和职责链设计模式。每个组件完成自己的部分，并请求其他组件处理剩余工作；只要每个组件接受相同的输入，我们就可以随意组合它们。

> **开闭原则**
> 
> 开闭原则指出，软件应对扩展开放，对修改关闭，即可以在不重写现有代码的前提下扩展功能。如第 3 章所述，这允许旧代码使用新代码，但前提是我们的设计允许人们想要进行的那种扩展。由于我们无法预料一切，因此在最初尝试扩展设计时，修改一两三次是正常的。换个角度看，我们构建的事物在使用和改进过程中会学会更好地完成工作 [Brand1995]。

## 7.4 练习

### 一次拆分

修改查询选择器代码，使类似 div#id 和 div.class 的选择器只被拆分一次，而不是每次调用 matchHere 时都重新拆分。

### 查找并修复错误

第一个正则表达式匹配器包含一个错误：模式 'a*b' 应该匹配字符串 'aab' 但没有匹配。找出失败原因并修复它。

### 单元测试

重写选择器和正则表达式的测试，以使用 Mocha。

### 使用查询选择器查找所有匹配项

修改查询选择器，使其返回所有匹配项，而不仅仅是第一个。

### 基于属性选择

修改查询选择器以处理 [attribute="value"] 选择器，以便（例如）div[align=center] 返回所有 align 属性值为 "center" 的 div 元素。

### 子选择器

表达式 parent > child 选择所有类型为 child 且是类型为 parent 的节点的直接子节点——例如，div > p 选择所有是 div 元素直接子节点的段落。修改 simple-selectors.js 以处理这种匹配。

### 使用正则表达式查找所有匹配项

修改正则表达式匹配器，使其返回所有匹配项，而不仅仅是第一个。

### 使用正则表达式匹配一个或多个

扩展正则表达式匹配器以支持 +，表示“一个或多个”。

### 匹配字符集

添加一个新的正则表达式匹配类，用于匹配集合中的任何字符，以便 Charset('aeiou') 匹配任何小写元音。

### 使重复更高效

重写 RegexpAny，使其不重复重新匹配文本。

### 惰性匹配

到目前为止我们看到的正则表达式都是贪婪的：它们会尽可能多、尽可能早地匹配。另一种选择是惰性匹配，即表达式只匹配所需的最少内容。例如，给定字符串 "aab"，使用表达式 /ab*/ 的匹配器会匹配两个字母（因为 /b*/ 在有 'b' 时会匹配一个 'b'），但惰性匹配只会匹配第一个字母（因为 /b*/ 可以匹配零个字母）。为 * 运算符实现惰性匹配。

### 可选匹配

? 运算符表示“可选”，因此 /a?/ 匹配零个或一个字母 'a'。实现此运算符。

## 解析表达式

定义的术语：有限状态机、字面量、解析器、优先级、标记、图灵机、格式良好、YAML

在第 7 章中，我们通过构建对象来创建正则表达式。像我们为 HTML 选择器所做的那样，将它们写成字符串可以节省大量输入，但如果要这样做，我们需要某种东西将这些字符串转换为所需的对象。换句话说，我们需要编写一个解析器。

| 含义 | 字符 |
|---|---|
| 任何字面字符 c | c |
| 输入开头 | ^ |
| 输入结尾 | $ |
| 前一项的零次或多次 | * |
| 或 | \| |
| 分组 | (...) |

表 8.1：正则表达式语法。

表 8.1 显示了我们将要处理的语法。完成后，我们应该能够将 /^([a|b])*$z$/ 解析为“文本开头”、“任意数量的 ‘a’、‘b’ 或 ‘$’”、“单个 ‘z’”和“文本结尾”。（我们在斜杠内编写正则表达式，以将其与字符串区分开。）为保持简单，我们将创建一个对象树（图 8.1），而不是第 7 章中的正则表达式类的实例；练习将处理后者。

> 请不要编写解析器
> 
> 对人们来说易于阅读的语言通常对计算机来说难以理解，反之亦然，因此我们需要解析器将人类友好的表示法转换为计算机友好的表示。然而，世界不需要更多文件格式；如果您需要配置文件或查找表，请使用 CSV、JSON、YAML 或其他已有缩写的格式，而不是自行发明一种格式。

![](img/ef0b32257c91306664f4afb70f15ec6f_109_0.png)

图 8.1：将正则表达式解析结果表示为树。

## 8.1 我们如何将文本分解为标记？

标记是文本的一个原子，例如构成数字的数字或构成变量名的字母。在我们的语法中，标记是特殊字符 *、|、(、)、~ 和 $，以及任何一个或多个其他字符的序列（这些序列算作一个多字母标记）。这种分类指导了解析器的设计。

- 如果字符是特殊字符，则为其创建一个标记。
- 如果它是字面量，则将其与当前字面量合并（如果存在），或开始一个新字面量。
- 由于 ~ 和 $ 根据位置既可以是特殊字符也可以是普通字符，因此我们必须根据它们出现的位置，将它们视为单独的标记或字面量的一部分。

我们可以将这些规则几乎直接翻译成代码，以创建一个对象列表，其键为 kind 和 loc（location 的缩写），并带有用于字面量值的额外键 value：

```javascript
const SIMPLE = {
 '*': 'Any',
 '|': 'Alt',
 '(': 'GroupStart',
 ')': 'GroupEnd'
}

const tokenize = (text) => {
 const result = []
 for (let i = 0; i < text.length; i += 1) {
   const c = text[i]
   if (c in SIMPLE) {
     result.push({ kind: SIMPLE[c], loc: i })
   } else if (c === '~') {
     if (i === 0) {
       result.push({ kind: 'Start', loc: i })
     } else {
       combineOrPush(result, c, i)
     }
   } else if (c === '$') {
     if (i === (text.length - 1)) {
       result.push({ kind: 'End', loc: i })
     } else {
       combineOrPush(result, c, i)
     }
   } else {
     combineOrPush(result, c, i)
   }
 }

 return result
}

export default tokenize
```

辅助函数 combineOrPush 正是说到做到。如果列表中最近添加的项不是字面量，则新字符成为一个新标记；否则，我们将新字符追加到正在构建的字面量中：

```javascript
const combineOrPush = (soFar, character, location) => {
  const topIndex = soFar.length - 1
  if (soFar.length === 0 || (soFar[topIndex].kind !== 'Lit')) {
    soFar.push({ kind: 'Lit', value: character, loc: location })
  } else {
    soFar[topIndex].value += character
  }
}
```

我们可以用一个三行的测试程序来试一下：

```javascript
import tokenize from './tokenizer-collapse.js'

const test = "a*b"
const result = tokenize(test)
console.log(JSON.stringify(result, null, 2))
```

```json
[
  {
    "kind": "Start",
    "loc": 0
  },
  {
    "kind": "Lit",
    "value": "a",
    "loc": 1
  },
  {
    "kind": "Lit",
    "value": "*",
    "loc": 2
  },
  {
    "kind": "Lit",
    "value": "b",
    "loc": 3
  },
  {
    "kind": "Any",
    "loc": 4
  }
]
```

这个简单的分词器可读、高效，但也是错误的。问题在于表达式 /ab*/ 表示“一个 a 后跟零个或多个 b”。然而，如果我们在读取时将 a 和 b 合并，就会得到“零个或多个 ‘ab’ 的重复”。（如果你没有发现这个问题，不要难过：我们在实现下一步之前也没有注意到这个问题！）

解决方案是在此阶段将每个常规字符视为其自身的字面量，然后稍后再合并。这样做还可以消除处理 ~ 和 $ 的嵌套 if：

```javascript
const SIMPLE = {
  '*': 'Any',
  '|': 'Alt',
  '(': 'GroupStart',
  ')': 'GroupEnd'
}
```

```javascript
const tokenize = (text) => {
  const result = []
```

