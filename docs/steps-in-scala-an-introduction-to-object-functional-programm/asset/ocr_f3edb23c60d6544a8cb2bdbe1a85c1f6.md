newFolder This returns an object that represents a folder. Although for the moment we do not distinguish programmatically between a file and a folder, we have two dimensions to consider: (i) the user's intentions, (ii) the underlying VFS implementation.

newTempFile This method returns a temporary file. Not all VFSs are required to implement this functionality.

resolve This provides an extra layer on top of newFile by actually resolving the underlying resource. If it does not exist, then the method returns None. The method contains a convenient alternative. In the VFS trait, we have chosen to give a default implementation where contains is based on resolve but specific implementations may choose to override the definitions and express the relationship in the opposite direction.

Overall, we have factory methods for paths and files, discovery methods that provide a file only when it can be resolved in the underlying storage, and informational methods about the root structure of the file system. Under Windows, for example, the native file system has more than one root point.

# 9.1.4 VFile API

Let us now turn our attention to the VFile API, shown in Figure 9.2.

asNative This returns a virtual file as a NativeFile. The latter is the default implementation we give later regarding a native file system. This method should not attempt to do any transformation to a native file. Instead, it should wrap an existing NativeFile instance as an Option. It provides a convenient utility when the client code either knows it manipulates native files or this has been determined by a call to isNative.

isFile.isFolder These return true if and only if the VFile instance represents a file or folder respectively.

children This returns an Iterable of files (or folders) that exist under a particular virtual folder. Each virtual file returned is described by its complete path, that is its path includes its parent. This method resembles listFiles of java.io.File. The main difference is that we do not return an array or list but rather an Iterable. This is in accordance with usual practice, where we just iterate over the children of some folder and do whatever actions during the iteration step.

childrenNames This returns just the names of the virtual folder children. Implementations are free to compute the names either using children directly

```
children.map(\_ .name)
```

or using some other ad hoc and more efficient way.