
## 9.1 类型、要求和 API

### 9.1.1 类型

team needed a systematic way to handle both the local file system and the Network File System (NFS)¹ uniformly.

Our basic notions are those of the file system (VFS) and the type of files (VFile) a file system supports. For example, in Java the native file system is implicitly assumed by the java.io.File, which plays the role of a VFile. But it is better if we separate the two. Of course, there will be some connection – and we will shortly propose a plausible connection – but the design should reflect the fact that each one of the two serves a semantically distinct role.

A VFS abstracts away the underlying storage medium. The details of this medium may well constrain the way the respective VFile function or the operations that they support. When a VFS is attached (or mounted in Unix parlance) to the system in read-only mode, then it is not possible to modify any file contained in it. Having the storage medium as the starting point, a VFile, on the other hand, is a provided entity. We expect that operations that deal directly with the underlying medium will be delegated to appropriate functionality in the VFS.

From the above discussion, one might go ahead and model a VFile as a VFS-dependent entity, reflecting this directly in the relevant type:

```
trait VFile[VFS]
```

But the truth is that although we clearly expect a VFS to play a fundamental role in the implementation, the most important user-viewable entity is that of a VFile. So, we express a VFS in terms of what it provides:

```
trait VFS[VFile]
```

for some type VFile that will support a virtual file API.

¹ NFS is a network file system protocol originally developed by Sun Microsystems. It was originally described in RFC 1094 at http://www.ietf.org/rfc/rfc1094.txt.

### 9.1.2 设计目标

Our requirements are modest. Although we intend to give a quite usable implementation, programming a full-fledged library is not our goal. Separation of concerns and type safety are certainly on the agenda. We achieve the first by the essential separation and, for what it is worth, the explicit representation of VFS and VFiles.

This is in contrast to the native Java API which blurs the distinction of a file system that implicitly exists and a native-only file abstraction.

As far as type safety is concerned, as shown above, we expect that each VFS type is related to a particular VFile type. Thus, VFS types are separated by what kind of files they provide. Generally, VFiles from different VFSs will not be compatible, unless of course they can be considered as such for the sake of generality. Just to give a practical example, let us assume that all the lower-level details of how we read bytes from and how we write bytes to a file are properly implemented. Then, providing a generic file copy operation where the source and target files cross the VFS boundary is not only legitimate but also desirable, at least as a first approximation. We say “as a first approximation” because lower-level implementation details of a file system may demand a more ad hoc approach.

In the following sections, we present our API and explain the rationale and expectations of the defined operations.

### 9.1.3 VFS API

The API is presented in Figure 9.1. Notice the declared type, in the spirit of our previous discussion:

```
trait VFS[T <: VFile[T]]
```

Of course, VFS [T <: VFile[T]] seems a bit more complicated than VFS [VFile] but we will come to that in detail after we present the VFile API. For now, the nontrivial, semantical, methods are as follows.

- **mkpath** Given a string, the method returns a path interpretation for that string. This may sound unnecessary in that we could always directly call the path constructor Path(), thus letting our path library handle the different underlying operating system (OS) semantics. But we are missing one point here: Path() can surely handle the OS semantics, although now we are one design layer above that. Our interest, having resolved the path issues, has shifted to some other functionality on top of the provided one. For this particular reason, it is wise to anticipate new semantics for the extra design layer.

- **roots** This returns the file system roots. Here, we borrow the idea from file systems that have more than one root point. The accompanying root method just returns the zero-indexed root, which by convention we can call the default one.

- **container** This returns the container of the VFS. A VFS, being virtual, can reside practically anywhere. If all those places can be captured by the ideas developed in this chapter, then we can expect that a nested VFS exists within some generic file, its

```scala
package scalabook.file

import scalabook.path.Path

object VFS {
  type AnyFile = VFile[_]
}

trait VFS[T <: VFile[T]] {
  def name: String

  def mkpath(name: String): Path

  def roots: List[T]

  def root = roots(0)

  def container: Option[VFS.AnyFile]

  def isContained = container.isDefined

  def newTempFile(prefix: String, suffix: String): T

  def newFile(path: Path): T

  def newFile(path: String): T = newFile(mkpath(path))

  def newFolder(path: Path): T = newFile(path)

  def newFolder(path: String): T = newFolder(mkpath(path))

  def resolve(path: Path): Option[T]

  def resolve(path: String): Option[T] =
    resolve(mkpath(path))

  def contains(path: Path) = resolve(path).isDefined

  def contains(path: String) = resolve(path).isDefined

  override def toString = "VFS(" + name + ")"
}
```

Figure 9.1 The VFS API.

container. The type of that container is worth a comment:

```
type AnyFile = VFile[_]
```

The underscore in VFile[_] means that we do not actually care about the exact type. At any particular moment, where we use it, it is _some_ type and in Scala it is called an _existential type_. Just because we do not name this type, we cannot explicitly reuse it. The conceptually derived method `isContained` is implemented using `container` by checking the returned `Option` value.

**newFile** This returns an object that represents a file. This is a fundamental method. Only the VFS knows what its files look like and how they behave, so the VFS is the canonical file factory. We need to make one comment on the method though. The semantics of whether the method actually creates a new file at the underlying storage medium or whether it just creates a virtual representation of such a file (a file-to-be) are up to the particular VFS implementation. For some VFSs it might be more relevant to return files that only exist, while for others new files are returned at will, independently of their existence. The java.io.File API belongs to the latter category.

Notice how we have two overloaded methods, one taking a `Path` as input type and a second taking a `String`. We have introduced the second one because of a design choice we made in the Path implementation. In particular our implicit definition

```
object Path {
  implicit def string2path(path: String) = this(path)
  def apply(path: String): Path = ...
}
```

in the path factory object will always convert a String to a Path if the definition is in scope. If only the version of `newFile` with the Path input parameter existed, then every client use of `newFile` with a string, as in

```
SomeVFS.newFile("somePath")
```

would result, by the compiler, in an equivalent call

```
SomeVFS.newFile(Path("somePath"))
```

This way we would lose the opportunity to let the VFS construct the path, using `mkpath`, which is exactly what the implementation of `newFile` with a `String` parameter does:

```
def newFile(path: String) = newFile(mkpath(path))
```

newFolder This returns an object that represents a folder. Although for the moment we do not distinguish programmatically between a file and a folder, we have two dimensions to consider: (i) the user's intentions, (ii) the underlying VFS implementation.

newTempFile This method returns a temporary file. Not all VFSs are required to implement this functionality.

resolve This provides an extra layer on top of newFile by actually resolving the underlying resource. If it does not exist, then the method returns None. The method contains a convenient alternative. In the VFS trait, we have chosen to give a default implementation where contains is based on resolve but specific implementations may choose to override the definitions and express the relationship in the opposite direction.

Overall, we have factory methods for paths and files, discovery methods that provide a file only when it can be resolved in the underlying storage, and informational methods about the root structure of the file system. Under Windows, for example, the native file system has more than one root point.

### 9.1.4 VFile API

Let us now turn our attention to the VFile API, shown in Figure 9.2.

asNative This returns a virtual file as a NativeFile. The latter is the default implementation we give later regarding a native file system. This method should not attempt to do any transformation to a native file. Instead, it should wrap an existing NativeFile instance as an Option. It provides a convenient utility when the client code either knows it manipulates native files or this has been determined by a call to isNative.

isFile.isFolder These return true if and only if the VFile instance represents a file or folder respectively.

children This returns an Iterable of files (or folders) that exist under a particular virtual folder. Each virtual file returned is described by its complete path, that is its path includes its parent. This method resembles listFiles of java.io.File. The main difference is that we do not return an array or list but rather an Iterable. This is in accordance with usual practice, where we just iterate over the children of some folder and do whatever actions during the iteration step.

childrenNames This returns just the names of the virtual folder children. Implementations are free to compute the names either using children directly

```
children.map(_.name)
```

or using some other ad hoc and more efficient way.
