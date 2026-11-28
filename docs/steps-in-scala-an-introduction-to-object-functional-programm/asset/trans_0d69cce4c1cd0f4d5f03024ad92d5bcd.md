

package A {
  package B {
    class a(x:Int) {
      def get = x
    }
  }
}
```

当这段代码被编译时，它会创建一个名为 A 的目录，并在该目录内创建另一个名为 B 的目录，其中将包含文件 a.class。类似于内部类，嵌套包和/或类定义了一个作用域，从而影响类和/或类成员的“可见性”。请参考以下示例代码：

```
package A {
  package B {
    class a(x:Int) {
      def get = x
      def obj2 = new A.C.a("OK")
    }
  }
  package C {
    class a(x: String) {
      def get = x
      def obj3 = new _root_.C.a(4.0)
    }
  }
}
package C {
  class a(x: Double) {
    def get = x
  }
}
```

请注意，方法 obj3 返回一个属于与包 A 处于同一层级的包 C 的类 a 的实例。此外，请注意，类名前加有符号 _root_，这是根包的名称，即位于包层次结构顶部的包。Scala 的一个特性是，如果在顶层定义了一个类，则不能在另一个同名类中使用它。Scala 会报错，说类型 a 不是包 <root> 的成员。包可能会影响不同包中类成员的可见性。当类的成员声明为 private[this] 时，这意味着它只能从包含它的对象中访问。如果我们使用包名代替 this，则该成员可以由此包及该包内声明的包访问。例如，如果我们使用访问修饰符 private[parsing]，并且有以下包层次结构

```
scala.util
scala.util.parsing
scala.util.parsing.combinator
```

那么该方法或字段将仅从最后两个包中可访问。

包中声明的类可以使用 import 命令进行 *导入*，如前面所述。该命令提供一些选项，可用于控制将导入哪些类、方法、对象等。在最简单的情况下，我们可以指定确切要导入的内容。例如，使用命令

```
import A.a, b
```

我们要求 Scala 加载恰好两个成员。此外，完全可以为成员指定新名称，如下所示：

```
import A.a => {α, b}
```

现在，α 将代表 A。下划线作为通配符，可用于导入所有内容。尽管如此，以下“惯用法”

```
import A.{a=>_, _}
```

将导入除 A 之外的所有成员。关于 import 命令最后需要知道的一件事是，可以在源文件的任何位置使用导入。

## 2.19 文档注释

如前面在第 1 章中所述，可以通过在源代码的任何位置放置符号 // 来在代码中放置注释。此外，通过将代码段括在符号 /* 和 */ 之间，可以强制 Scala 完全忽略该代码段。一般来说，注释可用于强制语言处理器忽略源代码的某一部分，以及/或包含当然会被忽略但解释源代码功能的文本。在许多情况下，这些注释作为构建参考手册的基础。为了便于构建此类文档，Java 编程语言的设计者引入了所谓的文档注释，或简称 doc-comments。这些注释允许程序员直接在代码中包含参考注释，这些注释可用于生成参考文档。Scala 提供对类似 Java 的 doc-comments 的支持，包含此类注释的源代码可以使用 scaladoc 实用程序进行处理。处理的结果是一组 HTML 文件。

doc-comment 以符号 `/**` 开头，以符号 `*/` 结尾。文档注释描述紧随注释之后的标识符。在 doc-comment 中，第一个句点之前的所有内容都被视为标识符的摘要。当然，什么是好的摘要是风格问题，因此我们不会试图规定读者在 doc-comments 中写什么。可以在 doc-comment 中添加 HTML 标签以增强可读性、提供可能包含特定详细信息的文档链接等。前导星号（*）字符以及制表符和空格将被丢弃。此外，可以在 doc-comment 中使用多种不同的标签。这些标签可以保存特定类型的信息。

`@author` 标签可用于指定类或特质的作者。如果有多个作者，则应使用不同的 `@author` 标签分别指定每位作者。`@version` 标签应用于指定类或特质的版本号。由于同一软件的不同版本可能会引入新功能、添加或删除功能等，跟踪特定更改发生的时间非常有用。此需求由 `@since` 标签中存储的信息来满足。`@param` 标签可用于解释参数的功能。每个参数都应有相应的标签行。每行应包含标签，后跟参数名，再跟描述。`@return` 标签应用于描述方法返回的内容。`@see` 标签提供了一种在最终文档中包含引用的方法。如果标签后跟简单文本，则该标签将被替换为“另请参阅:”，标签的文本将出现在下一行。文本可以是普通文本（例如，书名）、HTML 超链接标签，或类似于以下标签中的文本：

```
@see package.class#member label
```

其中 `package.class#member` 是任何有效的 Scala 引用名称，而 `label` 是构建的超链接中出现的文本。`@throws` 为生成的文档添加“抛出”子标题。最后，由文本标记的 `@deprecated` 添加一条注释，指示被注释的内容不应再使用。带有 doc-comments 的类定义的一个相对完整的示例如图 2.3 所示，而渲染输出可见于图 2.4。

```
package Cell

/**
 * Package <code>Cell</code> defines class
 * <code>Cell</code>.
 */

/**
 * Class <code>Cell</code> implements a simple
 * storage cell into which one can store numbers.
 * The class can be instantiated by either supplying
 * an initial value or by assuming its initial value
 * is equal to zero.
 *
 * @author Dimitrios-Georgios Storageopoulos-Harisias
 *
 * @version 1.0
 */
class Cell (protected var contents : Int){
  /** Creating a new instance of this class with no value
   * specified implies that the number 0 is to be stored
   * in the object.
   */
  def this ( ) = this(0)
  /** Method <code>get</code> should be
   * used to retrieve the value currently
   * stored in the storage cell.
   *
   * @return The current contents of the cell.
   */
  def get( ) = contents
  /** Method <code>set</code> should be
   * used to alter the contents of the cell.
   *
   * @param N The new value to be stored
   * in this storage cell.
   */
  def set(n: Int) = {
    contents = n
  }
}
```

图 2.3. 带有 doc-comments 的简单 Scala 包/类。

## 2.20 注解

注解是一种特殊的注释，不会直接影响任何程序的预期含义，但它们提供了关于程序应如何编译、部署或执行的信息。从某种意义上说，注解补充了 doc-comments。例如，方法前的注解 @deprecated，如下所示

### 类 cell

- 包：所有对象和类
- 包
- Cell

java.lang.Object
类 cell

类 cell 扩展 ProtectedContentImpl

类 cell 实现一个简单的存储单元，可用于存储数字。可以通过提供初始值来实例化该类，也可以假设其初始值等于零。

作者：Andreas Georges Spyropoulos - Harris

版本：1.0

### 其他构造函数摘要

| cell() | 创建此类的新实例且未指定任何值，意味着要在对象中存储数字 0 |

### 方法摘要

| get() | 应使用方法 get 来检索当前存储在存储单元中的值。 |

| set(int i) | 应使用方法 set 来更改单元的内容。 |

### 从 ArrayRef 继承的方法

图 2.4 由图 2.3 中的代码生成的参考文档。

