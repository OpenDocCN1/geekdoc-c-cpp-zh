# THE CAT COMMAND (TO CREATE A FILE)

Syntax: cat [directional operator] <filename>

Example 1: $cat > book1
After Pressing enter key, you will find the cursor positioned in the next line,
Waiting for you to type the matter that you want to store in the file 'book1'.
Then enter Ctrl+ d which indicates the end of file character.

Example 2: $cat test
This command displays the content of a file.

Example 3: $cat test1 test2 > newest
It concatenates the contents of two files and stores them in third file. In example3 this would create newest which contains contents of test1 and test2. If newest already contains something it would be overwritten.

Example 4: $cat test1 test2 >> newest
The contents of test1 and test2 should get appended to newest content. This command uses 'append output redirection operator', >> as shown in Example4.

# DISK RELATED COMMANDS

The UNIX file system is installed usually on a hard disk. The system administrator has to regularly monitor the integrity of the file system and the amount of disk space available. Neglecting this may eventually lead to a system crash. The commands usually used for the upkeep of hard disk are:

# THE DF COMMAND (CHECKING DISK FREE SPACE)

The “df” command in UNIX tells you how much free space is left on each “partition” on the hard disk drive. Each partition represents a different type of space, for different usage. The “/” partition, usually called the “root” partition.

Example 1: $df
// (dev/root): 12678blocks 27857i-nodes

Example 2: $ df -ivt

| Filesystem | 1K-blocks | Used | Available | Use% | Mounted on |
|---|---|---|---|---|---|
| /dev/hdb2 | 75790304 | 2172088 | 69768240 | 4% | / |
| /dev/hdb1 | 101089 | 14830 | 81040 | 16% | /boot |
| none | 510724 | 0 | 510724 | 0% | /dev/shm |