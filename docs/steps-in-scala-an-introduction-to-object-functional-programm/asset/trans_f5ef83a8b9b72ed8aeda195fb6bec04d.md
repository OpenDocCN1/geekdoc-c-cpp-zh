

## 10.3 Glob 风格匹配实现

朝着实现某个具体 `FileMatcher` 的目标，我们观察到，glob 模式的匹配器可以被视为一种特殊的 `FileMatcher`，它仅作用于文件的路径：

```scala
package scalabook.file.matcher

trait FilePathMatcher extends VFileWithStar.FileMatcher {
  def matches(file: AnyFile) = matchesPath(file.path)

  def matchesPath(path: Path): Boolean
}
```

```scala
package scalabook.file.matcher

class ExtensionMatcher(ext: String) extends FilePathMatcher {
  def matchesPath(path: Path) =
    path.extension.toLowerCase == ext.toLowerCase
}
```

然后，图 10.5 中的 glob 风格匹配器是 `FilePathMatcher` 的另一种特殊情况。关于 glob 实现有两点值得特别说明。首先，我们为类名使用前缀 `Weak` 来表示我们不支持完整的 glob 风格匹配，遵循 Unix 传统。仅支持简单的文件名匹配。

**练习 10.1** 查阅 C 函数 `fnmatch` 的 Unix 手册页，以了解 glob 模式的全部潜力。在 Unix shell 下，这通常通过执行命令 `man fnmatch` 来实现。相关信息也可以在互联网上轻松找到。然后，借鉴 `fnmatch` 的思想，扩展当前的 glob 模式实现。

其次，我们不编写任何功能齐全的 glob 解释器。相反，为了解释 glob 模式，我们利用正则表达式的强大功能。我们遵循几条规则，将模式直接转换为正则表达式。

- 我们转义任何反斜杠 `\\`、句点 `.`、方括号 `[` 和 `]`、美元符 `$`、圆括号 `(` 和 `)` 以及插入符 `^`，因为它们在正则表达式中有特殊含义。
- 我们小心地先转义反斜杠本身，然后再转义其他字符（如方括号），否则它们会被转义两次。

```scala
package scalabook.file.matcher
import util.matching.Regex
import scalabook.path.Path

class WeakGlobMatcher(glob: String)
  extends FilePathMatcher {

  val globRE = new Regex("(?i)" + glob
    .replace("\\", "\\\\")
    .replace(".", "\\.")
    .replace("|", "\\|")
    .replace("(", "\\(")
    .replace(")", "\\)")
    .replace("[", "\\[")
    .replace("]", "\\]")
    .replace("?", ".?")
    .replace("*", ".+")
    .replace("^", "\\^")
    .replace("$", "\\$"))

  def matchesPath(path: Path) =
    globRE.pattern.matcher(path.name).matches

  def toREString = globRE.pattern.toString
  override def toString = glob
}
```

图 10.5 实现文件名弱 glob 风格匹配的类。

- 我们将星号 "*" glob 运算符（表示 *任意字符出现一次或多次*）转换为等价的正则表达式形式 ".+"。
- 我们将问号 "?" glob 运算符（表示 *任意字符出现零次或一次*）转换为正则表达式形式 ".?"。
- 我们添加前缀 "^" 和后缀 "$"，以便随后匹配整个输入，即整个文件名。
- 我们使用 (?i) 特殊结构，指示底层正则表达式引擎不区分大小写。或者，我们可以省略此部分，仅将区分大小写作为默认支持。

matchesPath 方法使用 Regex 类暴露的 val pattern 来为文件名获取合适的匹配器。请注意，pattern 是 JDK 包 java.util.regex 中 Pattern 类型，因此代码依赖 Java 特性才能工作。另一个实现细节是，每次需要针对文件名进行 glob 匹配时，我们都会构建一个匹配器。如果利用 java.util.regex.Matcher 可以重复使用这一事实，可以节省几个 CPU 周期。

通常，Java 程序员要么忘记了这种行为，要么对此一无所知。无论如何，Matcher 的相关方法和 Java 文档都很清楚。

```
public Matcher reset(CharSequence input)
```

用新的输入序列重置此匹配器。重置匹配器会丢弃其所有显式状态信息，并将其追加位置设置为零...

因此，按照上述建议，可以将 globRE 重命名为 globREMatcher，以便更好地反映其用途，然后再调用一次来获取匹配器

```scala
val globREMatcher = new Regex("" + glob
    .replace("\\", "\\\\")
    ...
    .replace("~", "\\~" + "$").matcher("")
```

最后，修改 WeakGlobMatcher 中 matchesPath 的实现，使用匹配器而不是模式。

```scala
def matchesPath(path: Path) =
    globREMatcher.reset(path.name).matches
```

现在，我们已经在第 2.15 节中介绍了正则表达式。一切似乎都已就绪，可以立即使用，但细心的读者可能会认为我们已经跨越了语言边界，或者更现实地说，跨越了库边界。Regex 是一个完全有效的 Scala 类，但我们的实现通过使用 Pattern 和 Matcher（两者都位于 JDK 包 java.util.regex 下）深入到了纯 Java 领域。这是不可避免的吗？这是必要的吗？

在讨论这样做的原因（如果有的话）之前，让我们考虑一下使用纯 Scala API 的方法。查看 Regex，方法 findFirstIn 值得关注，似乎符合目的：

```
def findFirstIn(source : CharSequence): Option[String]
```

可选地返回给定字符序列中此正则表达式的第一个匹配字符串，如果不存在则返回 None。

回到 glob 匹配问题，很容易看出，如果 glob 模式匹配，那么肯定有一个第一个匹配，并且 findFirstIn 显然会返回 Some(x)。反之，如果 findFirstIn 返回 Some(x)，其中 x 是匹配字符串，那么显然我们的 glob 模式匹配了！再次，我们更改 globRE 并修补 matchesPath，这样我们现在就坚持

```scala
val globRE = new Regex("^" + glob
.replace("\\", "\\\\")
...
.replace("^", "\\^") + "$")
def matchesPath(path: Path) =
globRE.findFirstIn(path.name).isDefined
```

### 10.3.1 关于（非）纯 Scala 实现的说明

回到问题上来，偏离纯 Scala 方法并非完全是有意为之。我们认为这反映了现实世界的情况。在其他情况下，我们可能会出于几个原因而采取类似行动。

- 我们太习惯于用 Java 编程，以至于算法所需的要素几乎就在我们眼前以 JDK 术语呈现。即使超越了 *初级 Scala 程序员* 的水平，这种行为也可能持续存在。虽然没有研究来分析相关行为，但可能起关键作用的一个因素是编码在 Java 和 Scala 之间的百分比分配。
- 我们刚接触 Scala 编程，直接来自 Java 背景。与前一种情况一样，熟悉的 JDK 类和相关编程惯用法可以轻松且即时地被调用。
- Scala 库本身缺乏必要的功能。如今这并不罕见。事实上，有人可能会认为 Scala 仍然需要更多的库才能达到临界质量，使其变得“功能齐全”。在这种情况下，我们不可避免地不得不求助于 JDK 或某些外部 Java 库。
- Scala 库包含必要的功能，但方式并不十分令人满意。这里，令人满意对不同的人可能意味着不同的事情：
  - 快速
  - 设计良好
  - 彻底
  - 内存高效
  - 易于理解

仅举几例。上述因素的组合也是可能的。

“易于理解”部分非常有趣。Scala 作为一门面向对象函数式语言，与当前主流编程不同。一个被教导以某种风格或特定语言思维的程序员，可能难以掌握这种面向对象与函数式编程融合的精髓。在最初的几步中，它甚至可能感觉“非自然”。在那些时刻，来自之前语言（如 Java）的技术和代码可能会派上用场。

