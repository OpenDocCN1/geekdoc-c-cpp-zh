When I run this program on my Windows system, which doesn't have a DVD drive but has a solid-state disk (SSD) and a memory card, I see this information:

```
Drive name: C:\\
Format: NTFS
Type: Fixed
Root directory: C:\\
Total space: 0
Volume label:
Free space: 289063848752
Available space: 289063848752
Total size: 509571963024

Drive name: D:\\
Format: exFAT
Type: Removable
Root directory: D:\\
Total space: 0
Volume label:
Free space: 196831477760
Available space: 196831477760
Total size: 196832395264
```

On my Mac, drive letters are not available, but you can also see Ram and Network types as they are accessible using File APIs on Unix-based systems:

```
Drive name: /
Format: hfs
Type: Fixed
Root directory: /
Total space: /
Volume label: /
Free space: 1703323930048
Available space: 1700770786048
Total size: 249769230336

Drive name: /dev
Format: devfs
Type: Ram
Root directory: /dev
Total space: /dev
Volume label: /dev
Free space: 0
Available space: 0
Total size: 184832

Drive name: /net
Format: autofs
Type: Network
Root directory: /net
Volume label: /net
Free space: 0
Available space: 0
Total size: 0
```

# Working with the Path Class

For accessing files and directories, the names of the files and directories need to be defined—including parent folders. When you combine multiple folders and files using string concatenation operators, you can easily miss a separator character or use one too many characters. The Path class can help with this because this class adds missing separator characters, and it also deals with different platform requirements on Windows- and Unix-based systems.