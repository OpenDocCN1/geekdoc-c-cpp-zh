team needed a systematic way to handle both the local file system and the Network File System (NFS)¹ uniformly.

# 9.1 Types, requirements and API

# 9.1.1 Types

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

# 9.1.2 Design goals

Our requirements are modest. Although we intend to give a quite usable implementation, programming a full-fledged library is not our goal. Separation of concerns and type safety are certainly on the agenda. We achieve the first by the essential separation and, for what it is worth, the explicit representation of VFS and VFiles.

¹ NFS is a network file system protocol originally developed by Sun Microsystems. It was originally described in RFC 1094 at http://www.ietf.org/rfc/rfc1094.txt.