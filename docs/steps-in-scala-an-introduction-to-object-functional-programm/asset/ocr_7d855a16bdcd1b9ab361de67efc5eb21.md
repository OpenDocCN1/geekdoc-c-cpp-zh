We always have to think of the path semantics we need when transforming strings to paths. The introduction of the UnixPath factory gives us one more alternative to take into account.

# 8.6.4 Combining paths

The truth is that there is a particular piece of code that has been repeated in a few places without any attempt on our part to factor it out in some trait. The last implementation part of Figures 8.3, 8.4 and 8.5 is identical!

```
def /(that: String) = Path.combine(this, that)
def /(that: Path) = Path.combine(this, that)
```

In the companion object, the corresponding definitions are:

```
object Path { // continued
  def combine(a: Path, b: String): Path = combine(a, Path(b))

  def combine(a: Path, b: Path) =
    (a.isAbsolute, b.isAbsolute) match {
      case (_, true) => error(
        "Cannot concatenate path </%s>" +
        " with absolute path </%s>".format(a, b))
      case (_, false) => Path(a.fullName + "/" + b.fullName)
    }
}
```

The basic idea in the first case statement is that in a path composition p1 / p2, where p1 is visually the left part and p2 is the right part, p2 cannot be an absolute path. In all other cases, we simply concatenate the full names using the normal / separator.

# 8.7 Notes on representation

It is obvious that for all Path subclasses we have chosen the full path name as the main representation. This is evident from the several constructor definitions:

```
class UnixPath(fullName: String) extends Path
class UNCPath(fullName: String) extends WinPath
class DriveAbsPath(fullName: String) extends WinPath
```

The corresponding type hierarchy is shown in figure 8.7.