
removeRedundantSlashes(
 path,
 0,
 lastNonSlashIndex(path, anySlash),
 anySlash)
}

In order to parse a path under Windows and in accordance with our design, we must proceed from the beginning of the string on a character-by-character basis, until we have enough information for the type of path. The details are shown in Figure 8.6 and we analyze them briefly.

```
def parseWinPath(path: String) = {
 val len = path.length
 val ch0 = path.charAt(0)
 len match {
 case 1 =>
 parseSimplePath(path, true)
 case _ =>
 val ch1 = path.charAt(1)
 if (isAnySlash(ch0) && isAnySlash(ch1))
 new UNCPath(
 // ** +
 removeRedundantSlashes(
 path, 2, lastNonSlashIndex(path, true), true))
 else if (len > 2 &&
 isDriveLetter(ch0) &&
 ':' == ch1 &&
 isAnySlash(path.charAt(2))) {
 val prefix = path.substring(0, 2) // C:
 val rest = path.substring(2)
 val suffix = removeRedundantSlashes(
 rest, 0, lastNonSlashIndex(rest, true), true)
 new DriveAbsPath(prefix + suffix)
 } else
 parseSimplePath(path, true)
 }
}
```

Figure 8.6 Parsing a path under Windows.

path elements. The initial decision-making procedure is around the length of the input string. If the length is just one, then we delegate to parseSimplePath. Otherwise, meaning that the string is at least two characters long, we must see the exact character value at the initial positions.

If the first two characters are slashes, then an UNCPath is parsed

```
new UNCPath(
"//" +
removeRedundantSlashes(
path, 2, lastNonSlashIndex(path, true), true))
```

and we manually preserve the initial "//", since we do not want them to be absorbed or destroyed by a call to removeRedundantSlashes.

Otherwise, if the length is at least three characters, such that the initial three characters form an absolute drive designator in the form \\x:\\, then an AbsDrivePath is parsed

```
val prefix = path.substring(0, 2) // C:
val rest = path.substring(2)
val suffix = removeRedundantSlashes(
rest, 0, lastNonSlashIndex(rest, true), true)
```

```
new DriveAbsPath(prefix + suffix)
```

and we are being careful to not put the whole input string through removeRedundantSlashes and lastNonSlashIndex.

### Question 8.2 Can you spot the reason why we need to treat the input string specially?

## 8.6.3 Canonical paths

So far, the Path factory can handle any underlying operating system curiosities by selectively calling the appropriate internal method, either parseWinPath or parseUnixPath. But since the UnixPath implementation is the canonical one and a great deal of applications would expect to use paths outside their dominant environment, that is the file system, we provide one more factory method:

```
object Path { // continued
object UnixPath {
def apply(path: String): Path =
if ("" equals path)
EmptyPath
```

```
else
parseUnixPath(path)
}
}
```

We are in effect saving a platform-specific decision, stating that the default Path implementation is that of UnixPath. The advantage of the new addition is that it gives us the opportunity to construct a UnixPath directly, if we know a priori that the semantics of the client code require that kind of construction and nothing more elaborate that would engage platform-specific decisions.

Giving a plausible example, imagine that we are under Windows, where UNCPaths apply and that we are manipulating URIs via the java.net.URI API:

```
scala> import java.net._
import java.net._

scala> val uri = new URI("http://path/resource")
uri: java.net.URI = http://path/resource

scala> val path = uri.getPath
path: java.lang.String = /path/resource

scala> val uri2 = new URI("path")
uri2: java.net.URI = path

scala> val path2 = uri2.getPath
path2: java.lang.String = path
```

The interpreter session demonstrates that the path of a URI may start with a /. Let us assume that some client code manipulates the path part of a URI, translating it to an absolute path using a simple string concatenation

```
Path("/" + uri.getPath)
```

But now remember that we are under Windows, our library has created an UNCPath, since uri.getPath already starts with a /.

The above example is simple but the same simple, or rather innocent, thinking can lead to bugs. And if it can, then according to Murphy's Law it most certainly will.

We always have to think of the path semantics we need when transforming strings to paths. The introduction of the UnixPath factory gives us one more alternative to take into account.

## 8.6.4 Combining paths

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

## 8.7 Notes on representation

It is obvious that for all Path subclasses we have chosen the full path name as the main representation. This is evident from the several constructor definitions:

```
class UnixPath(fullName: String) extends Path
class UNCPath(fullName: String) extends WinPath
class DriveAbsPath(fullName: String) extends WinPath
```

The corresponding type hierarchy is shown in figure 8.7.

![](img/1d93a217ba0f7374acd433e22f6df501_346_0.png)

Figure 8.7 Basic implemented path hierarchy.

Choosing fullName as the primary representation simply means that all client-code operations using fullName directly are efficient.

## 8.8 Notes on visibility

Up to now, all the trait and class definitions are public. Normally, we would like the companion object Path, via its apply method, to be the only interface point to the path library: an external user should see only this factory method and none of the above constructors.

If we are certain that we have all the needed implementation classes and no class may subclass Path in the future, then we can make the Path trait a sealed one and, of course, provide the implementation of the subclasses in the same source unit. If we are not sure we are done with subclassing Path, then we can encapsulate all the definitions inside a package and then make the constructors of the subclasses of Path package-private. The two features can be combined, so that the only user-visible API for constructing a Path is the companion object:

```
package scalabook.path
...
sealed trait Path { ... }
...
class UnixPath private[scalabook.path](val fullName: String) ...
... etc ...
```

## 8.9 Testing paths

Let us define a couple of utility methods that will help us observe how several path characteristics are represented by our path library:

```
def testS(s: String) = testP(Path(s))
```

```
def testP(p: Path) {
    println("path.class   : " + p.getClass.getName)
    println("path         : " + p)
    println("path.parent  : " + p.parent)
    println("path.name    : " + p.name)
    println("path.relative: " + p.relative)
    println("path.parts   : " + p.parts)
}
```

For the rest of our tests in this section, we assume that we have imported the implicit definition string2path of page 318, via an import Path._ statement.

## 8.9.1 User-friendliness

Implicits are our best friends:

```
scala> "usr" / "bin"
res0: scalabook.path.Path = usr/bin
```

The first string is “caught” by string2path and converted to a Path. After that, a normal call on method / of the newly created Path is issued.

We can even go a bit further and save one keystroke per path part:

```
implicit def symbol2path(s: Symbol) = Path(s.name)
symbol2path: (Symbol)scalabook.path.Path
```

```
scala> testP('usr / 'bin)
path.class   : scalabook.path.UnixPath
path         : usr/bin
path.parent  : usr
path.name    : 'bin'
path.relative: usr/bin
path.parts   : List(usr, bin)
```

Equality works as expected (or is it not?):

```
scala> "/usr" / "bin" == "/usr/bin"
res1: Boolean = false
```
