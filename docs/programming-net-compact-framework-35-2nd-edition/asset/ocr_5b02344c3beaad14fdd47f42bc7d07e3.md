# # 5 Storage

In this chapter, we examine the .NET Compact Framework's capabilities for accessing local storage, concentrating on file I/O and registry access.

# ## 5.1 Smart-Device Data Storage

STORAGE IS AN AREA where Windows CE-powered devices and desktop systems differ significantly. The differences are unseen at the API level, and indeed a common set of APIs—both native and managed—work in both environments. To see the differences, you need to dig down below the level of the programming interfaces.

One difference involves the storage media. Desktop systems rely on rotating disk drives for storage, while Windows Mobile stores data in semiconductor-based storage devices. Among the benefits are performance and durability. Semiconductors allow faster data access times when compared to rotating media. Semiconductor memory is also more shock resistant compared to a rotating hard drive.

The form of semiconductors used for storage has changed over time. Prior to Windows Mobile 5.0, volatile RAM was used for the file system and system registry. Starting with Windows Mobile 5.0, nonvolatile forms of semiconductors, including NAND flash memory, have become the standard for Windows Mobile storage.

Another difference from desktop operating systems is the available file systems. On Windows Vista, NTFS is the standard file system with some support for various forms of the FAT file system for storage cards. With Windows Mobile, a transaction-safe version of the FAT file system, known as Transaction-Safe File System (TFAT), is the type used for the main file system.