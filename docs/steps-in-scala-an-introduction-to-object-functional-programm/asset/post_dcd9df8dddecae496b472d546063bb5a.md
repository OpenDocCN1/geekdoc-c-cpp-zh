
trait Path {
  def name: String
  def fullName: String
  def relative: Path

  def isEmpty: Boolean
  def isRoot: Boolean
  def isUNC: Boolean
  def isAbsolute: Boolean = isRelative
  def isRelative: Boolean = isAbsolute

  def /(that: String): Path
  def /(that: Path): Path

  def parent: Path

  def parts: List[String]

  def pathParts = parts.map(Path._)

  override def toString = fullName
  override def hashCode = fullName.hashCode

  override def equals(any: Any) =
    any.isInstanceOf[Path] &&
    any.asInstanceOf[Path].fullName == this.fullName
}

Figure 8.1 A path API given as a trait with partial implementation.

isRoot. This returns true if the path actually represents a file system root. For example, it must return true for / under Unix and for A:\\ B:\\ ... Z:\\ under Windows. The two methods with this name are the means to compose paths. parts This decomposes the path into a list of the path String elements. pathParts As the implementation shows, this method takes the result of parts and transforms it into paths. The Path(.) factory call is made on the companion object, which we will start implementing shortly.

Notice also how we have implemented isRelative and isAbsolute by mutual recursion. A subclass of Path is expected to provide an alternative implementation for one of them, whichever is more suitable for the particular case.

## 8.3 Empty paths

Empty paths play a special role and are represented by EmptyPath in Figure 8.2. They arise when, for example, we ask for the parent of a root path. Our convention is that the call of parent on the path representing "/" should return a special path with an empty string as its name. Also, when composing any path with EmptyPath, the latter is absorbed and the net result is the former. From Figure 8.2, there is one point in the implementation of EmptyPath that we have not defined yet, and it is the call Path(that) in method /(that: String). We have already met Path in the definition of the main trait but we need to present a few more implementation bits before delving into the Path object.

object EmptyPath extends Path {
  def name = ""
  def fullName = ""
  def relative = this

  def isEmpty = true
  def isRoot = false
  def isUNC = false
  override def isAbsolute = false
  override def isRelative = false

  def parts = Nil
  def parent = this

  def /(that: String) = Path(that)
  def /(that: Path) = that
}

Figure 8.2 The implementation of EmptyPath.

## 8.4 Unix paths

Unix paths are the simplest. One could say that they adhere to the canonical design. There is only one root and one type of absolute path, so the implementation is rather straightforward and is shown in Figure 8.3. We are somewhat careful with the implementation of methods parent and paths.

Regarding parent, when the path is the root (/) then, as discussed previously, we get the EmptyPath. For all other cases, we must check where the last / resides.

- If there is no / in the string representation of the path,
  case -1 => EmptyPath
  then the empty path is the result.
- If / appears last in the very first position of the string,
  case 0 => new UnixPath("/")

class UnixPath(val fullName: String) extends Path {
  def relative =
    new UnixPath(
      if(isAbsolute)
        fullName.substring(1)
      else
        fullName
    )

  def parent =
    if(isRoot)
      EmptyPath
    else {
      fullName.lastIndexOf('/') match {
        case -1 => EmptyPath
        case 0 => new UnixPath("/")
        case n => new UnixPath(fullName.substring(0, n))
      }
    }

  def name =
    fullName.substring(fullName.lastIndexOf('/') + 1)

  override def parts = {
    fullName.split("/") map {
      case "" => "/" // the root must be transformed
      case s => s
    } toList
  }

  def isUNC = false

  def isRoot = "/" == fullName

  def isEmpty = false

  override def isAbsolute = "/" == fullName.charAt(0)

  def /(that: String) = Path.combine(this, that)

  def /(that: Path) = Path.combine(this, that)
}

Figure 8.3 The implementation of UnixPath.

then the parent is the root. This is clearly the case, since if / is at zero index, then the path is in the form /somePath.

- Otherwise, for any position n of the last slash,
  case n => new UnixPath(fullName.substring(0, n))
  a substring up to n is what is needed to get the parent.

The implementation of parts exhibits some functional character:

```
override def parts =
fullName.split('/') map {
  case "" => "/" // the root must be transformed
  case s => s
} toList
```

First, we split the full name into parts, using / as the separator. We must keep in mind that split returns an array, so the transformation to a list is necessary. Then, we need to take care of the special nature of /. Let us see with an example. If we split the string "/usr/bin" according to the same rule, then the result will contain an empty string at the beginning of the generated array:

```
scala> "/usr/bin" split '/'
res0: Array[String] = Array(, usr, bin)
```

Unfortunately, the three string parts in the generated array, do not correctly represent paths. There is a problematic empty string at index zero. Just to remedy the situation, we resort to a simple transformation, the one shown above, via the higher-order function map.

As a final note regarding the implementation of UnixPath, the composition methods

```
def /(that: String) = Path.combine(this, that)
def /(that: Path) = Path.combine(this, that)
```

delegate to a method in the companion object.

## 8.5 Windows paths

Windows paths are a bit more complicated because of their variety. For our purposes, we will distinguish between

- simple paths, which we will represent using the UnixPath implementation,
- UNC paths for which we will implement a new UNCPath subclass of Path, and
- drive absolute paths, which start with something like C:\\; our corresponding implementation is class DriveAbsPath.

In order to relate UNCPath and DriveAbsPath, we define a subclass of Path

```
trait WinPath extends Path
```

and make them subclasses of WinPath.

Exercise 8.1 Under Windows and to the best of our knowledge, there are two more cases one has to consider. In particular, there are directory relative paths, which are in the form \somepath and drive relative paths that look like C:somepath. Notice the missing drive letter in the former case and the missing backslash in the latter case. After studying the implementations we give for the path types mentioned above, implement these two missing path types. How is path composition affected?

### 8.5.1 Simple paths

If we would like to reuse the implementation of UnixPaths for simple (relative) Windows paths, of course we need to take care of the slash-backslash difference. For that reason, we will for now assume and later show how to implement our paths in some normalized form, where only forward slashes appear. There is actually no pragmatic problem with this approach, since we can easily verify that java.io.File under Windows, when given a path with forward slashes, will properly handle it as if they were backslashes:

```
scala> new java.io.File("C:/windows")
res0: java.io.File = C:\\windows
```

Notice the automatic transformation of / to \\ in the above interactive session, performed on a Windows machine.

### 8.5.2 UNC paths

The implementation of UNCPath is shown in Figure 8.4. As in UnixPath, the most interesting methods are parent and parts. For example, parent has to see where exactly the last / resides and break the path string representation accordingly. Also, parts checks whether the UNCPath just represents "//", in which case it is just a root.

We consider an UNCPath to be a root path if and only if the length of its string representation equals two. These two characters will be "//". Notice how we follow the general rule of normalized paths, according to which slashes are the sole path separators, regardless of the underlying platform.

### 8.5.3 Drive absolute paths

Drive absolute paths are implemented using DriveAbsPath in Figure 8.5. These paths always start with χ; in their normalized form), where the variable χ denotes some character from A to Z and their lowercase counterparts. So a path is always at
