

```scala
package scalabook.file

import path.Path

object NativeFile {
  def apply(nfile: java.io.File) =
    new NativeFile(NativeFS.nkpath(nfile.getPath()))

  def apply(path: Path) = new NativeFile(path)

  def apply(path: String) =
    new NativeFile(NativeFS.nkpath(path))
}
```

图 9.5 原生文件伴生对象。

**outputStream** 这使用 java.io.FileOutputStream 来访问原生文件的字节以供写入用途。与 inputStream 的情况一样，当此流不再需要时，始终是调用者的责任关闭此流。

**children** 这利用了 java.io.File 的 listFiles 方法，但我们需要在此处小心。事实上，根据 javadocs 它返回

表示由此抽象路径名所表示的目录中的文件和目录的抽象路径名数组。如果目录为空，则数组为空。如果此抽象路径名不表示目录，或发生 I/O 错误，则返回 null。

因此，我们将可能的 null 值映射到 Scala 的 Array()，即空数组构造函数

```scala
case null => Array()
```

以及任何其他“正常”结果（即数组），映射到另一个数组，该数组包含从原生对象创建的我们所需的对象

```scala
case array => array.map { file =>
  NativeFile(file.getPath)
}
```

当然，所有需要的类型，例如 Array() 构造函数的类型，都由 Scala 编译器推断。

**childrenNames** 这也使用 Java 原生 API 来获取所需的名称。

NativeFile 中有一个 VFile 不存在的额外方法：nativeJavaFile。它返回底层的 java.io.File，以便可能需要它的客户端代码使用。如果我们的 API 非常完整，能够提供至少 java.io.File 提供的所有功能，那么这个额外方法的必要性根本就不会存在。例如，仅举几个缺失的情况，目前没有为实际创建与文件夹相关的原生资源提供支持。也没有在操作系统级别删除底层文件的支持。本质上，我们没有分别公开像 java.io.File.mkdir 和 java.io.File.delete 这样的方法。

**编程项目 9.1** 尝试使 API 更加完整，尽可能多地从 Java API 公开功能。最终目标是不再需要公开 Java API，就像我们使用 nativeJavaFile 方法所做的那样。并非每个 Java 方法都必须翻译为新 API 中的精确方法。毕竟，从设计角度来看，java.io.File API 还有很多不足之处。仅为了了解它有多糟糕，上面提到的 delete 方法仅返回一个 Boolean 来指示成功或失败。最好能让用户在失败时确切了解发生了什么，例如异常可能更能指示执行状态。

## 9.3 内存文件系统

我们现在将注意力转向另一种实现：完全驻留在内存中的文件系统。但这种实现有什么用处呢？显而易见的原因是效率。如果任何东西都保存在内存中，那么 I/O 操作就会快得多。另一个原因是运行时限制。在某些条件下，应用程序可能无法访问本地存储，这并不罕见。那么，基于文件的 API 应该使用内存文件系统。例如，小应用程序（参见第 6.11 节）通常在 Web 浏览器的受限环境中运行，并且不允许访问客户端磁盘。最后但同样重要的是，对黑客来说，一个非常好的理由是好奇心：如果我们有 VFS 抽象，我们能通过玩弄它走多远？

编译器也提供了一个内存文件系统很有用的用例，事实上 Scala 编译器使用一些内部抽象来使其能够处理内存文件。此外，在当今高度动态的 JVM 编程环境中，即时生成类并立即将其加载到应用程序空间中并不罕见。这种即时加载可以通过使用内存文件系统来实现。

从浏览图 9.6 可以明显看出，我们需要为 VFile 提供两个独立的抽象。MemoryFile 表示一个文件，MemoryFolder 表示其他 MemoryFile 和 MemoryFolder 的内存容器。正如我们稍后将看到的，MemoryFile 和 MemoryFolder 都派生自一个名为 MemFile 的父特质。但首先，让我们来看看 MemFS。

```scala
package scalabook.file

import scala.collection.mutable
import Path.Path

class MemFS(val name: String) extends VFS[MemFile] {
  private[this] val MemRoot: MemFile =
    new MemoryFolder(this, Path.UnixPath("/"))

  protected[file] val cache =
    mutable.HashMap[Path, MemFile](MemRoot.path -> MemRoot)

  def mkpath(name: String) = Path.UnixPath("/" + name)

  def roots = MemRoot :: Nil

  override def root = MemRoot

  def container = None

  def newTempFile(prefix: String, suffix: String) =
    throw new UnsupportedOperationException

  override def newFolder(path: Path) =
    cache.getOrElseUpdate(path, new MemoryFolder(this, path))

  override def newFile(path: Path) =
    cache.getOrElseUpdate(path, new MemoryFile(this, path))

  override def resolve(path: Path) = cache.get(path)

  override def toString = "MemFS(" + name + ")"
}
```

图 9.6 内存 VFS 的实现。

### 9.3.1 内存 VFS

MemFS 的组成部分如图 9.6 所示。

**name** 这是 MemFS 的名称。请注意，我们在构造函数中使用 val 声明，因此该字段在类外部可见。

**MemRoot** 这是一个表示文件系统唯一根的值。

**cache** 这实际上是我们实现的骨干。它是从 Paths 到 MemFiles 的 Map。我们采用的设计倾向于存储内存文件系统中所有文件和文件夹的完整路径。这可能是最直接的方法。但是，VFS 的层次结构性质又是如何体现的呢？答案是：隐式地，通过计算。由于我们知道所有文件的完整名称，对于每个父文件夹，我们可以计算出其包含的子项。

**mkpath** 这从字符串构造一个新的 Path，与人们通常期望的实现略有不同。我们不是将裸路径名传递给 Path 工厂，而是前置一个 /。原因是，根据我们的约定，内存文件路径必须是绝对路径。内存文件系统不跟踪相对路径。关于我们在此实现中遵循的路径语义，从使用 UnixPath 工厂可以清楚地看出，我们使用第 8.6.3 节中引入的规范路径表示。

**root** 这是唯一的 UnixRoot。由于这对所有 MemFS 实例都是通用的，将其重构为某个单例对象是个好主意。

**container** 这与原生文件系统实现一样返回 None。根据约定，MemFS 不包含在任何地方。

**newTempFile** 目前在我们的小型库中尚未实现。

练习 9.1 为 newTempFile 编写一个实现。你会如何生成随机文件名？

**newFile** 仅当文件存在于缓存中时才返回该文件。回顾第 9.1.3 节的讨论和图 9.1 的细节，我们可以看到，此 VFS 实现总是在底层文件或文件夹不存在时创建一个新的。但是，图 9.6 中的参考实现存在缺陷。

练习 9.2 你能发现错误吗？提供一个更好的实现。提示：请求 newFolder 且缓存中已存在相同路径的某个映射，并不一定意味着该映射指的是文件夹而不是文件。另外，如果需要，不要忘记更新缓存。

**newFolder** 仅当文件夹存在于缓存中时才返回该文件夹。此处也适用与 newFile 相同的语义。

**resolve** 如果路径存在，则查询缓存。

### 9.3.2 内存文件和文件夹

MemFile 是 MemoryFile 的父特质。前者定义如下：

```scala
sealed trait MemFile extends VFile[MemFile] {
  protected def combined(
    memFS: MemFS,
    full: Path,
    endingSlash: Boolean): MemFile =

  memFS.resolve(full) match {
```

