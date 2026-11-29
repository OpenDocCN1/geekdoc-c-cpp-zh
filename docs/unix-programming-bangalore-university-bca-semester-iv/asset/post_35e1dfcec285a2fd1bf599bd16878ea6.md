
## 2. Using chmod in Absolute (numeric) Mode

The second way to modify permissions with the chmod command is to use a number to specify each set of permissions for the file.

**Example 1:** $ chmod 700 myfile. This would assign the permission -rwx------ to myfile.

**Example 2:** $ chmod 744 file1 #numeric mode This would assign the permission -rwxr--r-- to file1.

## STANDARD UNIX STREAMS

Under normal circumstances every Unix program has three streams (files) opened for it when it starts up:

- 1. **stdin**: This is referred to as standard input and associated file descriptor is 0. This is also represented as STDIN. Unix program would read default input from STDIN.
- 2. **stdout**: This is referred to as standard output and associated file descriptor is 1. This is also represented as STDOUT. Unix program would write default output at STDOUT.
- 3. **stderr**: This is referred to as standard error and associated file descriptor is 2. This is also represented as STDERR. Unix program would write all the error message at STDERR.

## DIRECTORIES

A directory is a file whose sole job is to store file names and related information. All files, whether ordinary, special, or directory, are contained in directories.

UNIX uses a hierarchical structure for organizing files and directories. This structure is often referred to as a directory tree. The tree has a single root node, the slash character (/) and all other directories are contained below it.

A directory file is a special file that contains information about the various files stored in the directory, such as file locations, file sizes, times of file creation and file modifications. This special file can be read only by the UNIX operating system or programs expressly written to do directory processing. You may not view the content of the directory file, but you may use UNIX commands to inquire about these attributes of the directory. A file directory is like a telephone directory that contains address information about the files in it. When you ask UNIX to process a filename, UNIX looks up the specified directory to obtain information about the file. In each directory, you will always find two files:

- 1. . (single period)
- 2. .. (two consecutive periods)

The single period (.) refers to the current directory, and the two consecutive periods (..) refer to the directory one level up (sometimes referred to as parent directory).

The UNIX file system contains some standard directories which look like an inverted tree structure. The UNIX file system start with a directory called root. The root directory is denoted as slash (/). The subdirectories of root directory are bin, lib, usr, etc, tmp and dev. The root directory also contains a file called 'Unix' which is UNIX kernel.

Figure:

![](img/d42fbffd42ac2275b084d10611d05351_62_0.png)

The bin directory contains executable files for most of the UNIX commands.

The lib directory contains all the library functions provided by UNIX for programmers. The programs written in UNIX make use of these library functions in the lib directory.

The dev directory contains files that control various input/output devices. For each device there is a separate file.

The usr directory contains several directories, each associated with a particular user. These directories are created by the system when system administrator create user login for different users. The usr directory contains another directory called bin which contains additional unix command files.

The tmp directory contains the temporary files created by unix or by the users. These temporary files are automatically deleted when the system is shutdown or restart.

## Table List of standard UNIX directories

The directories have specific purposes and generally hold the same types of information for easily locating files. Following are the directories that exist on the major versions of UNIX:

| Directory | Description |
| :--- | :--- |
| / | This is the root directory which should contain only the directories needed at the top level of the file structure. |
| /bin | This is where the executable files are located. They are available to all users. |
| /dev | These are device drivers. |
| /etc | Supervisor directory commands, configuration files, disk configuration files, valid user lists, groups, ethernet, hosts, where to send critical messages. |
| /lib | Contains shared library files and sometimes other kernel-related files. |
| /boot | Contains files for booting the system. |
| /home | Contains the home directory for users and other accounts. |
| /mnt | Used to mount other temporary file systems, such as cdrom and floppy for the CD-ROM drive and floppy diskette drive, respectively. |
| /proc | Contains all processes marked as a file by process number or other information that is dynamic to the system. |
| /tmp | Holds temporary files used between system boots. |
| /usr | Used for miscellaneous purposes or can be used by many users. Includes administrative commands, shared files, library files and others. |
| /var | Typically contains variable-length files such as log and print files and any other type of file that may contain a variable amount of data |
| /sbin | Contains binary (executable) files, usually for system administration. For example, fdisk and ifconfig utilities. |
| /kernel | Contains kernel files. |

## Home Directory

The directory in which you find yourself when you first login is called your home directory.

You will be doing much of your work in your home directory and subdirectories that you'll be creating to organize your files.

You can go in your home directory anytime using the following command:

```
[amrood]$ cd ~
[amrood]$
```

Here ~ indicates home directory. If you want to go in any other user's home directory then use the following command:

```
[amrood]$ cd ~username
[amrood]$
```

To go in your last directory you can use following command:

```
[amrood]$ cd -
[amrood]$
```

## Absolute/Relative Pathnames

Directories are arranged in a hierarchy with root (/) at the top. The position of any file within the hierarchy is described by its pathname.

Elements of a pathname are separated by a /. A pathname is absolute if it is described in relation to root, so absolute pathnames always begin with a /.

These are some examples of absolute filenames.

```
/etc/passwd
/users/sjones/chem/notes
/dev/rdsk/Os3
```

A pathname can also be relative to your current working directory. Relative pathnames never begin with /. Relative to user amrood's home directory, some pathnames might look like this:

```
chem/notes
personal/res
```

To determine where you are within the filesystem hierarchy at any time, enter the command pwd to print the current working directory:

```
[amrood]$ pwd
/user0/home/amrood
[amrood]$
```

## Listing Directories

To list the files in a directory you can use the following syntax:

```
[amrood]$ ls dirname
```

Following is the example to list all the files contained in /usr/local directory:

```
[amrood]$ ls /usr/local
X11 bin gimp jikes sbin
ace doc include lib share
atalk etc info man ami
```

## Creating Directories

Directories are created by the following command:

```
[amrood]$ mkdir dirname
```

Here, directory is the absolute or relative pathname of the directory you want to create. For example, the command:

```
[amrood]$ mkdir mydir
[amrood]$
```

Creates the directory mydir in the current directory. Here is another example:

```
[amrood]$ mkdir /tmp/test-dir
[amrood]$
```

This command creates the directory test-dir in the /tmp directory. The mkdir command produces no output if it successfully creates the requested directory.

If you give more than one directory on the command line, mkdir creates each of the directories. For example:

```
[amrood]$ mkdir docs pub
[amrood]$
```

Creates the directories docs and pub under the current directory.

## Creating Parent Directories

Sometimes when you want to create a directory, its parent directory or directories might not exist. In this case, mkdir issues an error message as follows:

```
[amrood]$ mkdir /tmp/amrood/test
mkdir: Failed to make directory "/tmp/amrood/test";
No such file or directory
[amrood]$
```

In such cases, you can specify the -p option to the mkdir command. It creates all the necessary directories for you. For example:

```
[amrood]$ mkdir -p /tmp/amrood/test
[amrood]$
```

Above command creates all the required parent directories.

## Removing Directories:

Directories can be deleted using the rmdir command as follows:

```
[amrood]$ rmdir dirname
[amrood]$
```

> Note: To remove a directory make sure it is empty which means there should not be any file or sub-directory inside this directory.

You can create multiple directories at a time as follows:

```
[amrood]$ rmdir dirname1 dirname2 dirname3
[amrood]$
```

Above command removes the directories dirname1, dirname2 and dirname3 if they are empty. The rmdir command produces no output if it is successful.

## Changing Directories

You can use the cd command to do more than change to a home directory: You can use it to change to any directory by specifying a valid absolute or relative path. The syntax is as follows:

```
[amrood]$ cd dirname
[amrood]$
```

Here, dirname is the name of the directory that you want to change to. For example, the command:
