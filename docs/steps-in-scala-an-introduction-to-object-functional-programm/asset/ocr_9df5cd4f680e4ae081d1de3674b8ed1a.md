and the same holds for the definition of parts

```
```
override def parts =
if(isRoot)
fullName :: Nil
else
fullName.substring(0, 3) ::
fullName.substring(3).split('/').toList
```
```

# 8.6 Path factory

It is time to work out the implementation of the Path companion object. First, we will need a few utility methods.

```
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
```

Every Java Virtual Machine defines the "os.name" system property and under Windows its lowercase transformation contains the value "windows".2 We use this piece of information to recognize the underlying operating system. Also, we will obviously use isDriveLetter for paths under Windows.