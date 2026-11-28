```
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
```

Figure 8.1 A path API given as a trait with partial implementation.

isRoot. This returns true if the path actually represents a file system root. For example, it must return true for / under Unix and for A:\\ B:\\ ... Z:\\ under Windows. / The two methods with this name are the means to compose paths. parts This decomposes the path into a list of the path String elements. pathParts As the implementation shows, this method takes the result of parts and transforms it into paths. The Path(.) factory call is made on the companion object, which we will start implementing shortly.

Notice also how we have implemented isRelative and isAbsolute by mutual recursion. A subclass of Path is expected to provide an alternative implementation for one of them, whichever is more suitable for the particular case.

# 8.3 Empty paths

Empty paths play a special role and are represented by EmptyPath in Figure 8.2. They arise when, for example, we ask for the parent of a root path. Our convention