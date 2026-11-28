

def mkAllPaths(path: Path, all: List[Path]): List[Path] =
    val parent = path.parent
    if (parent.isEmpty)
        path :: all
    else
        mkAllPaths(parent, path :: all)
}

```scala
mkAllPaths(path, List()).foreach { path =>
    if (!path2vfile.contains(path))
        missingPaths(path) = true
}
```

```scala
missingPaths.foreach { path =>
    path2vfile(path) = new SyntheticZipFolder(this, path)
}
```

```scala
// add root
val rootFile =
    new SyntheticZipFolder(this, ZipFS.RootPath)
path2vfile(ZipFS.RootPath) = rootFile

}(nativeZip, path2vfile)
}
```

执行所有缓存和不存在目录项检测的方法是 loadEntries。首先，我们创建一个 NativeFile——即将用于实例化 java.util.zip.ZipFile 的那个——并将其存储在 val tmpJavaNative 中。缓存映射是 path2vfile。接下来，我们遍历所有条目并更新缓存映射。此过程让我们全面了解存档中包含的内容。但我们还没有完成，因为我们需要合成任何缺失的条目。嵌套实用方法 mkAllPaths 将路径作为输入，并生成该路径的所有层级的 List。然后我们检查父路径的层级，并记录在遍历存档条目时未发现的任何部分。

```scala
mkAllPaths(path, List()).foreach { path =>
    if (!path2vfile.contains(path))
        missingPaths(path) = true
}
```

检查路径层级的此过程会对存档中发现的所有路径重复，如外层循环所示。

```scala
path2vfile.foreach { case (path, _) =>
  ...
}
```

循环遍历 path2vfile 映射的条目，当然，从条目元组中我们只考虑路径。

最后，我们手动存储 ZipFS 根。

```scala
val rootFile = new SyntheticZipFolder(this, ZipFS.RootPath)
path2vfile(ZipFS.RootPath) = rootFile
```

然后返回元组 (nativeZip, path2vfile)，分别存储在 ZipFS 的 vals nativeZip 和 path2vfile 中。

剩余的方法是必须实现的常规 VFS 方法。

```scala
class ZipFS...{ //continued
  def newTempFile(prefix: String, suffix: String) =
    error("Unsupported operation")

  def name = toString

  override def toString = "ZipFS(" + source + ")"

  def mkpath(name: String) = Path.UnixPath("/") / name

  def newFile(path: Path) =
    resolve(path).getOrElse(NoFile.as[ZipFile])

  override def resolve(path: Path) = path2vfile.get(path)

  def container = Some(source)

  override def isContained = true

  def roots = List(path2vfile(ZipFS.RootPath))
}
```

ZipFS.RootPath 值在 ZipFS 对象中给出，我们还需要定义 NoFile。

## 9.4.3 Zip VFS 工厂对象

按照惯例，我们引入一个工厂对象。

```scala
package scalabook.file
import scalabook.path.Path

object ZipFS {
  val RootPath = Path.UnixPath("/")

  def apply(path: Path): ZipFS =
    new ZipFS(NativeFile(path))

  def apply(path: String): ZipFS =
    new ZipFS(NativeFile(path))

  def apply(vfile: AnyFile): ZipFS =
    new ZipFS(vfile)
}
```

## 9.4.4 不存在的 VFile

在实现 ZipFS 期间，特别是在其 newFile 方法中，出现了返回不存在的 VFile 的需求。我们分两步实现这样的 VFile：

```scala
package scalabook.file
import scalabook.path.Path

sealed class NoFileType extends VFile[NoFileType] {
  def path = Path("")
  def exists = false
  def isFile = false
  def isFolder = false
  def children = Nil
  def childrenNames = Nil

  private[this] def unsupported =
    throw new UnsupportedOperationException

  def /(that: String) = unsupported
  def /(that: Path) = unsupported
```

```scala
def inputStream = unsupported
def outputStream = unsupported

override def equals(any: Any) = this == any

def as[T <: VFile[T]] = this.asInstanceOf[T]
}
```

```scala
object NoFile extends NoFileType
```

第一步，我们定义一个具有适当类型的具体类，并将其声明为 sealed，以便客户端代码永远无法扩展它。第二步，我们使用这个 sealed 类来定义一个单例。不存在的 VFile 在所有情况下都有统一的行为，因此无需每次都创建新实例。

上述两步过程是必要的，因为直接定义单例无法满足 Scala 类型推断器：

```scala
scala> import scalabook.file._
import scalabook.file._
```

```scala
scala> object FooSingleton extends VFile[FooSingleton]
<console>:6: error: not found: type FooSingleton
       object FooSingleton extends VFile[FooSingleton]
                                 ^
```

```scala
scala> object FooSingleton extends VFile[FooSingleton.type]
<console>:6: error: illegal cyclic reference involving object
                       FooSingleton
          object FooSingleton extends VFile[FooSingleton.type]
                                  ^
```

在 Scala 中，单例具有其自身的类型，与其扩展的类的类型不同。

## 9.4.5 Zip VFile

虚拟 zip 文件不仅与容器 zip 文件系统紧密耦合，还与实际存档中的底层原生条目（至少就 Java 而言）紧密耦合：

```scala
package scalabook.file
```

```scala
class ZipFile(
  zipFS: ZipFS,
  val path: Path,
  entry: JavaZipEntry) extends VFile[ZipFile] {

  private[this] var childrenCache = List[ZipFile]()

  def inputStream =
    Some(zipFS.nativeZip.getInputStream(entry))

  def outputStream = None

  def children =
    if(!childrenCache.isEmpty)
      childrenCache
    else {
      val childrenBuffer = new mutable.ListBuffer[ZipFile]

      zipFS.path2vfile.foreach {
        case (tpath, tfile) =>
          if(tpath.isChildOf(path))
            childrenBuffer += tfile
      }

      childrenCache = childrenBuffer.toList
      childrenCache
    }
}
```

### 练习 9.5 实现 ZipFile 的其余方法。

另一个补充是 SyntheticZipFolder。回顾一下，我们为存档中所有缺失的目录条目在 ZipFS 缓存中创建合成条目。SyntheticZipFolder 的实例仅表示这些缺失条目：

```scala
// in the same package
class SyntheticZipFolder(zipFS: ZipFS, path: Path)
  extends ZipFile(zipFS, path, null) {

  override def isFolder = true

}
```

## 组合式文件匹配

## 10.1 匹配文件

既然我们拥有了所有文件机制，就可以基于它们构建一些抽象。首先，我们的动机是查找符合特定条件的文件这一反复出现的模式。那些更习惯在命令行工作的人——除非另有说明，否则我们指的是 Unix 命令行——肯定不止一次执行过此命令或相关命令：

```text
$ find . -type d -maxdepth 1
./.git
./chapter-cas
./chapter-ep
./chapter-file
./chapter-path
./chapter-patterns
./chapter-proguard
```

上述命令给出当前目录的所有子目录。`-type d` 指令表示“仅保留目录”，`-maxdepth 1` 不会深入层级超过当前目录。诚然，`find` 是一个非常有用的命令。读者可以搜索 Web 以获取有关 `find` 实用程序的更多信息。

回到 VFile API，这项任务似乎几乎不言而喻。文件夹的子项已经可用，因此我们只需挑选正确的子项：

```scala
scala> import scalabook.file._
import scalabook.file._
```

```scala
scala> val cwd = NativeFile(".")
cwd: scalabook.file.NativeFile = .
```

```scala
scala> cwd.children.filter(_.isFolder)
res0: Iterable[NativeFile] = Array(./git, ./chapter-cas, ...)
```

Scala 一行代码 cwd.children.filter(_.isFolder) 相当于 shell 一行命令 find . -type d -maxdepth 1。filter 方法固有的迭代过程仅选择与 _.isFolder 表达的特定条件匹配的子项。我们可以使用类似的方法仅选择常规文件而不是文件夹，而 Scala 的对象-函数特性及其对高阶函数的原生支持，通常使得这类目标成为一行代码的体验，或者非常接近，只要遵守排版限制即可。

```scala
cwd.children.filter(f => f.isFile && f.name.endsWith(".sh"))
```

这些高阶函数，比如我们在这里使用的 filter，是基本构建块。这些块就像程序员可以组合的小组件。我们所需要做的就是为它们提供适当的输入。输入本身可以像 _.isFolder 那样简单，也可以是更具组合性方法的结果，例如

```scala
f => f.isFile && f.name.endsWith(".sh")
```

如上所述。

我们实际上在这里讨论两种组合。第一种与高阶函数的组合有关。它没有出现在之前的示例中，但我们已强调其重要性。很容易想象使用 map 和 filter 等一系列函数应用，可以帮助我们选择具有适当类型的适当数据，这是函数式编程的传统自底向上方法：

```scala
cwd.filter(_.isFile).map(_.path)
```

第二种组合，即上述选择适当文件示例中明确体现的组合，与传递给 filter 的参数有关。在第一种情况下，即简单情况，选择基于一个简单函数，因为我们的 _.isFolder 只不过是对函数值的即时定义。我们可以使用 Scala 解释器来验证这种直觉，并检查类型和功能是否符合预期：

```scala
scala> val isFolderCheck = (f: NativeFile) => f.isFolder
isFolderCheck: (NativeFile) => Boolean = <function>
```

```scala
scala> cwd.children.filter(isFolderCheck)
res1: Iterable[NativeFile] = Array(./git, ./chapter-cas, ...)
```

