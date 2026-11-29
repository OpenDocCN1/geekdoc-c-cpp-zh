
without arguments, the mount command lists mounted file systems by their mount points, showing the device mounted at each mount point, the mount options used, and the time the file system was mounted.

## UNMOUNTING A FILE SYSTEM

The complement to mounting a file system is to unmount it using the /etc/umount command.

### There are two categories of file system damage:

### 1. Recoverable File System Damage

- This type of damage can be repaired using the fsck utility.
- Generally caused by improper shutdown or system crashes.
- File system data or meta data has not been stored on the disk and the file system state is inconsistent.
- Fsck can generally fix these problems using information stored in alternate superblocks.
- Any orphaned files/directories are placed in the lost+found directory at the top of the file system.
- Since the file name is not stored in the inode, these files are stored using the inode number for the file name.
- Restoring Files Versus Repairing a File System.
- Sometimes the file system damage is severe enough that it would take fsck several passes to repair the damage.
- In such cases, it might be more productive to newfs the file system, and reload the contents from backups.

### 2. Unrecoverable File System Damage

- Some types of disk corruption are not repairable using fsck.
- Superblock unreadable.
- Head crash
- Other hardware failure

## JOURNALING FILE SYSTEMS

- The benefit of using a journaled file system is that the system is more immune to data loss the nature of which is the result of a power failure or system crash.
- Large file systems often suffer significant data loss when a system crashes.
- Journaling file systems provide significant improvement in (reduced) reboot time, and data retention on large file systems.
- A drawback of using a journaled file system is that you have to reserve disk space for the journal. On most systems, the journal is a small meta-partition on the disk. down with a directive to log off. Users

## BACK-UP AND RESTORE

The three major backup programs are dump, tar and cpio.

The traditional UNIX backup programs are dump and restore. They operate on the drive as a collection of disk blocks, below the abstractions of files, links and directories that are created by the file systems. Unlike other backup software, dump backs up an entire file system on a device. It is unable to backup only part of a file system or a directory tree that spans more than one file system. The dump command does not write files and directories to tape, but rather writes the raw data blocks that comprise files and directories. When being used to extract data, restore stores temporary files in /tmp/ by default, if you are operating from a recovery disk with a small /tmp directory, you may need to set the TMPDIR environment variable to a directory with more free space for the restore to be successful.

It is also possible to backup data across the network to a tape drive attached to another computer with rdump and restore. Both programs rely upon remd and ruserok to access the remote tape drive. Therefore, the user performing the backup must be listed in the .rhosts file on the remote computer. The arguments to rdump and rrestore must be suitable to use on the remote computer.

tar operates in cooperation with the file system; it writes files and directories to tape. tar does not support the full range of options that are available from cpio, but it does not require the unusual command pipeline that cpio uses.

cpio is the original UNIX file interchange tape program for magnetic media. cpio has options (among many others) to perform byte-swapping, write a number of different archive formats, and pipe the data to other programs. This last feature makes cpio an excellent choice for installation media. cpio does not know how to walk the directory tree and a list of files must be provided through stdin.

cpio does not support backups across the network. You can use a pipeline and rsh to send the data to a remote tape drive.

## DAEMONS

All processes that keep running always without holding up any terminals and keep waiting for certain instructions either from the system or the user and then immediately get into action are called daemons. Swapper, init, cron, bdflush, vhandle are some examples of daemons. These daemons come into existence as soon as the system is booted and will be alive till the system is shut down. One cannot kill these processes prematurely.

## DOMAIN NAME SYSTEM (DNS)

Small networks rely on /etc/hosts to perform mappings of host names to IP addresses. The ARPANET also used a static HOSTS.TXT file. Its maintenance was becoming increasingly demanding as it was difficult to ensure the consistency of its entries. The solution was the Domain Name System (DNS), which has been adopted by the net and the Web. DNS introduces three key concepts:

- 1. A hierarchical organization of hostnames
- 2. A distributed database for performing the name-address mappings.
- 3. Deletion of authority to individual levels of the hierarchy

## DISTRIBUTED FILE SYSTEM

A distributed file system stores files on one or more computers called servers, and makes them accessible to other computers called clients, where they appear as normal files. There are several advantages to using file servers: the files are more widely available since many computers can access the servers, and sharing the files from a single location is easier than distributing copies of files to individual clients. Backups and safety of the information are easier to arrange since only the servers need to be backed up. The servers can provide large storage space, which might be costly or impractical to supply to every client. The usefulness of a distributed file system becomes clear when considering a group of employees sharing documents. There are many problems facing the design of a good distributed file system. Transporting many files over the net can easily create sluggish performance and latency, network bottlenecks and server overload can result. The security of data is another important issue: how can we be sure that a client is really authorized to have access to information and how can we prevent data being sniffed off the network? Two further problems facing the design are related to failures. Often client computers are more reliable than the network connecting them and network failures can render a client useless. Similarly a server failure can be very unpleasant, since it can disable all clients from accessing crucial information. The Coda project has paid attention to many of these issues and implemented them as a research prototype.

## REVIEW QUESTIONS

### Conceptual Type

- 1. What is unix system communication?
- 2. Write read command.
- 3. Write write command.
- 4. What is wall command?
- 5. What is the function of mesg command?
- 6. What is process scheduling?
- 7. Explain lr.lpr and lprm commands.
- 8. What is system administration?
- 9. What is user management?
- 10. What is system defined variable?
- 11. Who is called a superuser of a unix system?
- 12. What is restore?
- 13. What is menu interface?
- 14. What is set of command?
- 15. Expand: DNS and DFS.
- 16. What is domain?
- 17. What is DAEMONS?

### Analytical Type

- 1. Explain briefly unix system communication.
- 2. Write the use of write command.
- 3. Explain importance of system administrator.
- 4. Explain File System Maintenance.
- 5. What is the use of wall command?
- 6. Write a short note on mail command.
- 7. Write a note on: (i) News (ii) Mail.
- 8. Explain sending and handling mails.
- 9. What are the responsibilities of a system administrator?
- 10. Explain role of system administrator.
- 11. Discuss system start-up and shutdown.
- 12. Explain user management.
- 13. Write note on backup and restore.
- 14. Explain domain name system.
- 15. Write short note on checking the file system.
- 16. Explain system clock setting.
- 17. Explain distributed file system.
- 18. What is control statement? Explain different if statements with example.
- 19. Explain the following: a) Super user's privileges b) TAR command in Unix.
- 20. Explain networking tools.
