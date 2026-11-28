
```scala
class UNCPath(val fullName: String) extends WinPath {
  def isRoot = 2 == fullName.length

  def isUNC = true

  override def isAbsolute = true

  def isEmpty = false

  def name =
    fullName.substring(fullName.lastIndexOf('/') + 1)

  def relative = new UnixPath(fullName.substring(2))

  def parent = {
    if(isRoot)
      EmptyPath
    else
      fullName.lastIndexOf('/') match {
        case 1 => new UNCPath("//")
        case n => new UNCPath(fullName.substring(0, n))
      }
  }

  override def parts = {
    if(isRoot)
      "//" :: Nil
    else
      "//" :: fullName.substring(2).split('/').toList
  }

  def /(that: String) = Path.combine(this, that)
  def /(that: Path) = Path.combine(this, that)
}
```

Figure 8.4 The implementation of UNCPath.

at least three characters long. If it is exactly three characters long, then it is a root path:

```
def isRoot = 3 == fullName.length
```

The definition of parent follows the same philosophy as previously

```
def parent =
if(isRoot)
EmptyPath
```

```scala
class DriveAbsPath(val fullName: String) extends WinPath {
    def isRoot = 3 == fullName.length

    def isUNC = false

    override def isAbsolute = true

    def isEmpty = false

    def name =
        if (isRoot)
            ""
        else
            fullName.substring(fullName.lastIndexOf('/') + 1)

    def relative = new UnixPath(fullName.substring(3))

    def parent =
        if (isRoot)
            EmptyPath
        else
            fullName.lastIndexOf('/') match {
                case 2 => new DriveAbsPath(fullName.substring(0, 3))
                case n => new DriveAbsPath(fullName.substring(0, n))
            }
    }

    override def parts = {
        if (isRoot)
            fullName :: Nil
        else
            fullName.substring(0, 3) ::
            fullName.substring(3).split('/').toList
    }

    def /(that: String) = Path.combine(this, that)

    def /(that: Path) = Path.combine(this, that)
}
```

Figure 8.5 The implementation of DriveAbsPath.

```
else
fullName.lastIndexOf('/') match {
case 2 => new DriveAbsPath(fullName.substring(0, 3))
case n => new DriveAbsPath(fullName.substring(0, n))
}
```

and the same holds for the definition of parts

```
override def parts =
if(isRoot)
fullName :: Nil
else
fullName.substring(0, 3) ::
fullName.substring(3).split('/').toList
```

## 8.6 Path factory

It is time to work out the implementation of the Path companion object. First, we will need a few utility methods.

```
object Path {
implicit def string2path(path: String) = this(path)

val isWindows =
System.getProperty("os.name")
.toLowerCase.contains("windows")

def isDriveLetter(ch: Char) =
'a' <= ch && ch <= 'z' || 'A' <= ch && ch <= 'Z'

def isBackSlash(ch: Char) = '\\' == ch

def isSlash(ch: Char) = '/' == ch

def isAnySlash(ch: Char) = isSlash(ch) || isBackSlash(ch)

def getSlashF(anySlash: Boolean) =
if(anySlash) isAnySlash _ else isSlash _
}
```

Every Java Virtual Machine defines the "os.name" system property and under Windows its lowercase transformation contains the value "windows".2 We use this piece of information to recognize the underlying operating system. Also, we will obviously use isDriveLetter for paths under Windows.

The other methods are checks that decide whether a character is a slash or backslash. The last one, getSlashF is actually a method that returns a function. We can discover the exact type by using the interpreter:

```
scala> def getSlashF(anySlash: Boolean) =
| if(anySlash) isAnySlash _ else isSlash _
getSlashF: (Boolean) => (Char) => Boolean
```

This just means that the result of getSlashF is a function from Char to Boolean values. The first parentheses, (Boolean), mean of course that getSlashF takes one Boolean parameter.

Question 8.1 If, in the above interpreter session, we issue the command:

```
val f = getSlashF _
```

in order to get a function version of method getSlashF, then what is the type of f?

But what is the purpose of getSlashF? The implementation clearly shows that it selects the proper check for a forward slash or backslash character. Furthermore, it seems to distinguish two cases.

- In the first case, which happens if and only if the input parameter is true, isAnySlash is selected as the slash check. Here, we use the term "slash" in its generalized meaning, so it may be either a forward slash or a backslash.
- In the second case, isSlash is selected as the slash check.

So, getSlashF is a kind of dynamic slash check. As we will see shortly, under Windows any slash, either a forward one or a backslash, counts as a path separator. Under Unix, the (forward) slash character is the only separator. Did you know that in Unix this funny \/ directory can be created:

```
loverdos:-> mkdir funny; cd funny
loverdos:~/funny> ls -al
total 0
drwxr-xr-x  2 loverdos staff   68 Jun 18 06:24 .
drwxr-xr-x+ 119 loverdos staff 4046 Jun 18 06:24 ..
loverdos:~/funny> mkdir \\; ls -alF
total 0
drwxr-xr-x  2 loverdos staff   68 Jun 18 06:24 ./
drwxr-xr-x+ 119 loverdos staff 4046 Jun 18 06:24 ../
drwxr-xr-x  2 loverdos staff   68 Jun 18 06:27 \/
```

Of course, we cheat a little here. The directory name is just \\ and not \\/. The / part has been "created" by the F switch in ls -alF.

### 8.6.1 A few more utility methods

Since our path string representation is going to be normalized, we will need two more utility methods:

- removeRedundantSlashes and
- lastNonSlashIndex

The second one starts from the end of the input string and discards any slash characters:

```
object Path { // continued
  def lastNonSlashIndex(path: String, anySlash: Boolean) = {
    val isSlashF = getSlashF(anySlash)
    var index = path.length - 1
    while(index > 0 && isSlashF(path.charAt(index)))
      index -= 1
    index
  }
}
```

The second parameter, anySlash, is there to help pick up the correct slash-checking method. The code above has an imperative feeling. A more functional approach might look like:

```
object Path { // continued
  def lastNonSlashIndex2(path: String, anySlash: Boolean) = {
    val isSlashF = getSlashF(anySlash)

    def discoverIndex(index: Int): Int =
      if (index < 0)
        -1
      else if (isSlashF(path.charAt(index)))
        discoverIndex(index - 1)
      else
        index

    discoverIndex(path.length - 1)
  }
}
```

Instead of searching via a `while` loop and decreasing a var, which is a mutating operation, we use a helper method that counts down until either it reaches the beginning of the input string or it finds the first nonslash character. No state is mutated and counting down is achieved via selective subtraction.

The imperative version is a bit smaller. In such cases, coding style is a matter of taste and heritage. A programmer coming from an object-oriented background may directly resort to the first version. Yet, for such a programmer, it may be a great opportunity to start thinking in a different style. Note that `discoverIndex` is tail recursive.

The other method, `removeRedundantSlashes`, is a bit more complicated than `lastNonSlashIndex`:

```
object Path { // continued
  def removeRedundantSlashes(
    path: String, startIndex: Int,
    endIndex: Int, anySlash: Boolean) = {

    val sb = new StringBuilder
    var index = startIndex
    var previousWasSlash = false
    val isSlashF = getSlashF(anySlash)

    while(startIndex <= index && index <= endIndex) {
      val ch = path.charAt(index)

      if(isSlashF(ch)) {
        if(!previousWasSlash) {
          sb.append('/')
          previousWasSlash = true
        }
      } else {
        sb.append(ch)
        previousWasSlash = false
      }

      index += 1
    }

    sb.toString
  }
}
```

What we do here is to track the place where we see a slash, remember consecutive slash positions and collapse consecutive slashes to one /. All other characters are just copied through. This is again an imperative algorithm.

But we could provide a more declarative approach. For example, the one-liner

```
x.replaceAll("""[\\\\/]+""", "/")
```

can indeed remove redundant slashes of any kind, as can be seen by a quick experiment:

```
scala> "C:\\//usr//bin".replaceAll("""[\\\\/]+""", "/")
res0: java.lang.String = C:/usr/bin
```

Exercise 8.2 Use the previous one-liner approach or some other of your choice to make the algorithm implementing removeRedundantSlashes more functional/declarative.

### 8.6.2 The factory method

The heart of the Path object is its apply method:

```
object Path { // continued
def apply(path: String): Path =
if ("" equals path)
EmptyPath
else if (isWindows)
parseWinPath(path)
else
parseUnixPath(path)
}
```

It simply consults the value of isWindows, in order to call the appropriate algorithm that will build a normalized path out of a string value. Of the two algorithms, parseUnixPath is, as expected, the most straightforward one:

```
object Path { // continued
def parseUnixPath(path: String): UnixPath =
parseSimplePath(path, false)
}
```

```
def parseSimplePath(path: String, anySlash: Boolean) =
new UnixPath(
```
