
## STORAGE AND COMPRESSION FACILITIES

### COMPRESS COMMAND

Compress command compresses a file and returns the original file with .z extension. To uncompress this filename.Z file, use the uncompress filename command.

```
Syntax: compress [options] files
```

- -bn limit the number of bits in coding to n.
- -c write to standard output (do not change files).
- -f compress conditionally, do not prompt before overwriting files.
- -v Print the resulting percentage of reduction for files.

### UNCOMPRESS COMMAND

Uncompress command uncompresses a file and returns it to its original form.

```
Syntax: uncompress filename.Z
```

This uncompresses the compressed file to its original name.

- -c write to standard output without changing files

### CPIO COMMAND

cpio command is useful to backup the file systems. It copies file archives in from or out to tape or disk, or to another location on the local machine.

```
Syntax: cpio flags [options]
```

It has three flags: -i, -o, -p.

- cpio -i [options] [patterns]
  - cpio -i copies in files whose names match selected patterns.
  - If no pattern is used, all files are copied in.
  - It is used to write to a tape.
- cpio -o
  - Copy out a list of files whose names are given on standard output.
- cpio -p
  - Copy files to another directory on the same system.

### Options

- -a reset access times of input files.
- -A append files to an archive (must use with -o).
- -b swap bytes and half-words. Words are 4 bytes.
- -B block input or output using 5120 bytes per record.
- -c Read or write header information as Ascii character.
- -d create directories as needed.
- -l link files instead of copying.
- -o file direct output to a file.
- -r rename files interactively.
- -R ID reassign file ownership and group information to the user's login ID.
- -V print a dot for each file read or written.
- -s swap bytes.
- -S swap half bytes.
- -v print a list of filenames.

### DUMP COMMAND

dump command copies all the files in filesystem that have been changed after a certain date. It is good for incremental backups. This information about date is derived from /var/adm/dumpdates and /etc/fstab.

```
Syntax: /usr/sbin/dump [option [argument ...] filesystem]
```

- 0-9 This number is dump level. 0 option causes entire filesystem to be dumped.
- b blocking factor taken into argument.
- d density of tape default value is 1600.
- f place the dump on next argument file instead of tape.
- This example causes the entire file system (mnt) to be dumped on /dev/rmt/c0t0d0BEST and specifies that the density of the tape is 6250 BPI.
- /usr/sbin/dump 0df 6250 /dev/rmt/c0t0d0BEST /mnt
- for more info type man dump at command line.

### PACK COMMAND

Pack command compacts each file and combines them together into a filename.z file. The original file is replaced. Pcat and unpack will restore packed files to their original form.

Syntax: Pack options files

- Print number of times each byte is used, relative frequency and byte code.
- -f Force the pack even when disk space isn't saved.
- To display Packed files in a file use pcat command pcat filename.z
- To unpack a packed file use unpack command as unpack filename.z.

### TAR COMMAND

tar command creates an archive of files into a single file. Tar copies and restore files to a tape or any storage media.

Syntax: tar [options] [file]

Examples:

tar cvf /dev/rmt0 /bin /usr/bin creates an archive of /bin and /usr/bin, and store on the tape in /dev/rmt0.
tar tvf /dev/rmt0 will list the tape's content in a /dev/rmt0 drive.
tar cvf - 'find . -print' > backup.tar will creates an archive of current directory and store it in file backup.tar.

Functions:

- c creates a new tape.
- r append files to a tape.
- t print the names of files if they are stored on the tape.
- x extract files from tape.

Common Options:

- -b n use blocking factor of n.
- -l print error messages about links not found.
- -L follow symbolic links.
- -v print function letter (x for extraction or a for archive) and name of files.

## UNIX ENVIRONMENT AND BASIC UTILITIES

### INTRODUCTION

An important Unix concept is the environment, which is defined by environment variables. Some are set by the system, others by you, yet others by the shell or any program that loads another program.

A variable is a character string to which we assign a value. The value assigned could be a number, text, filename, device or any other type of data.

For example, first we set a variable TEST and then we access its value using echo command:

```
[amrood]$ TEST="Unix Programming"
[amrood]$ echo $TEST
Unix Programming
```

Note: Environment variables are set without using $ sign but while accessing them we use $ sign as prefix. These variables retain their values until we come out of the shell.

When you login to the system, the shell undergoes a phase called initialization to set up various environment. This is usually a two-step process that involves the shell reading the following files:

- /etc/profile
- .profile

The process is as follows:

1. The shell checks to see whether the file /etc/profile exists.
2. If it exists, the shell reads it. Otherwise, this file is skipped. No error message is displayed.
3. The shell checks to see whether the file .profile exists in your home directory. Your home directory is the directory that you start out in after you log in.
4. If it exists, the shell reads it; otherwise, the shell skips it. No error message is displayed.

As soon as both of these files have been read, the shell displays a prompt:

```
$
```

This is the prompt where you can enter commands in order to have them execute.

Note: The shell initialization process detailed here applies to all Bourne type shells but some additional files are used by bash and ksh.

### The .profile File

The file /etc/profile is maintained by the system administrator of your UNIX machine and contains shell initialization information required by all users on a system.

The file .profile is under your control. You can add as much shell customization information as you want to this file. The minimum set of information that you need to configure includes:

- The type of terminal you are using
- A list of directories in which to locate commands
- A list of variables affecting look and feel of your terminal.

You can check your .profile available in your home directory. Open it using vi editor and check all the variables set for your environment.

### Setting the Terminal Type

Usually the type of terminal you are using is automatically configured by either the login or getty programs. Sometimes, the autoconfiguration process guesses your terminal incorrectly.

If your terminal is set incorrectly, the output of commands might look strange, or you might not be able to interact with the shell properly.

To make sure that this is not the case, most users set their terminal to the lowest common denominator as follows:

```
[amrood]$ TERM=vt100
[amrood]$
```

### Setting the PATH

When you type any command on command prompt, the shell has to locate the command before it can be executed.

The PATH variable specifies the locations in which the shell should look for commands. Usually it is set as follows:

```
[amrood]$ PATH=/bin:/usr/bin
[amrood]$
```

Here each of the individual entries separated by the colon character, :, are directories. If you request the shell to execute a command and it cannot find it in any of the directories given in the PATH variable, a message similar to the following appears:

```
[amrood]$ hello
hello: not found
[amrood]$
```

There are variables like PS1 and PS2 which are discussed in the next section.

### PS1 and PS2 Variables

The characters that the shell displays as your command prompt are stored in the variable PS1. You can change this variable to be anything you want. As soon as you change it, it'll be used by the shell from that point on.

For example, if you issued the command:

```
[amrood]$ PS1="=>"
=>
=>
=>
```

Your prompt would become =>. To set the value of PS1 so that it shows the working directory, issue the command:

```
=> PS1="[\u@\h \W]\$"
[root@ip-72-167-112-17 /var/www/tutorialspoint/unix]$
[root@ip-72-167-112-17 /var/www/tutorialspoint/unix]$
```

The result of this command is that the prompt displays the user's username, the machine's name (hostname), and the working directory.

There are quite a few escape sequences that can be used as value arguments for PS1; try to limit yourself to the most critical so that the prompt does not overwhelm you with information.

| Escape Sequence | Description |
| --- | --- |
| \t | Current time, expressed as HH:MM:SS. |
| \d | Current date, expressed as Weekday Month Date |
| \n | Newline. |
| \s | Current shell environment. |
| \W | Working directory. |
