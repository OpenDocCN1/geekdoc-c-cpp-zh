Here is the information about all the listed columns:

+   1. First Column: represents file type and permission given on the file. Below is the description of all type of files.
+   2. Second Column: represents the number of memory blocks taken by the file or directory.
+   3. Third Column: represents owner of the file. This is the Unix user who created this file.
+   4. Fourth Column: represents group of the owner. Every Unix user would have an associated group.
+   5. Fifth Column: represents file size in bytes.
+   6. Sixth Column: represents date and time when this file was created or modified last time.
+   7. Seventh Column: represents file or directory name.

In the ls -l listing example, every file line began with a d, -, or l. These characters indicate the type of file that's listed.

| Prefix | Description |
| :--- | :--- |
| - | Regular file, such as an ASCII text file, binary executable or hard link. |
| b | Block special file. Block input/output device file such as a physical hard drive. |
| c | Character special file. Raw input/output device file such as a physical hard drive |
| d | Directory file that contains a listing of other files and directories. |
| l | Symbolic link file. Links on any regular file. |
| p | Named pipe. A mechanism for interprocess communications |
| s | Socket used for interprocess communication. |

# Meta Characters

Meta characters have special meaning in Unix. For example * and? are meta characters. We use* to match 0 or more characters, a question mark ? matches with single character.

For example:

```
[amrood]$ls ch*.doc
```