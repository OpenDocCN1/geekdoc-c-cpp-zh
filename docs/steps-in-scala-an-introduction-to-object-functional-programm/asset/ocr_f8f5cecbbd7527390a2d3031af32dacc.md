path elements. The initial decision-making procedure is around the length of the input string. If the length is just one, then we delegate to parseSimplePath. Otherwise, meaning that the string is at least two characters long, we must see the exact character value at the initial positions.

If the first two characters are slashes, then an UNCPath is parsed

```
new UNCPath(
"//" +
removeRedundantSlashes(
path, 2, lastWonSlashIndex(path, true), true))
```

and we manually preserve the initial "//", since we do not want them to be absorbed or destroyed by a call to removeRedundantSlashes.

Otherwise, if the length is at least three characters, such that the initial three characters form an absolute drive designator in the form \\x:\\, then an AbsDrivePath is parsed

```
val prefix = path.substring(0, 2) // C:
val rest = path.substring(2)
val suffix = removeRedundantSlashes(
rest, 0, lastWonSlashIndex(rest, true), true)
```

```
new DriveAbsPath(prefix + suffix)
```

and we are being careful to not put the whole input string through removeRedundantSlashes and lastWonSlashIndex.

Question 8.2 Can you spot the reason why we need to treat the input string specially?

# 8.6.3 Canonical paths

So far, the Path factory can handle any underlying operating system curiosities by selectively calling the appropriate internal method, either parseWinPath or parseUnixPath. But since the UnixPath implementation is the canonical one and a great deal of applications would expect to use paths outside their dominant environment, that is the file system, we provide one more factory method:

```
object Path { // continued
object UnixPath {
def apply(path: String): Path =
if ("" equals path)
EmptyPath
```