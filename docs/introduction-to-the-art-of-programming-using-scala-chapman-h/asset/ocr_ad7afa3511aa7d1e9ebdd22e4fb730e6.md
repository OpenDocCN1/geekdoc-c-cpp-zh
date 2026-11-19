```
mlewis@mlewis-laptop:~$ pwd
/home/mlewis
mlewis@mlewis-laptop:~$
```

In this case, the directory is /home/mlewis. After printing the output we get a new prompt to enter the next command.

**Aside**

In Unix and Linux systems, the base of the entire file system is /. That is why it appears at the beginning of the /home/mlewis directory. A directory that begins with / is an absolute directory.

The next command we want to enter is the ls command. Type in ls, followed by an Enter and you will get a listing of all of the files in your current directory. This is the most basic usage of the command. You can also use it to see the contents of some other directory by following the ls command with a directory name. Here we see a listing of the contents of the root directory.

```
mlewis@mlewis-laptop:~$ ls /
bin dev initrd lib lost+found opt sbin tmp vmlinuz
boot etc initrd.img lib32 media proc srv usr vmlinuz.old
cdrom home initrd.img.old lib64 mnt root sys var
```

If you list a directory and it does not start with / then it will be a relative directory. So what you list will be appended to the end of the current directory. You might have a directory called Desktop in the current directory. Typing in ls Desktop will list the contents of the Desktop directory under the current directory.

```
mlewis@mlewis-laptop:~$ ls Desktop
AdobeReader.desktop QtCreator.desktop
```

You can also specify multiple files or directories and they will all be listed as seen here.

```
mlewis@mlewis-laptop:~$ ls Desktop /
/:
bin dev initrd lib lost+found opt sbin tmp vmlinuz
boot etc initrd.img lib32 media proc srv usr vmlinuz.old
cdrom home initrd.img.old lib64 mnt root sys var
Desktop:
AdobeReader.desktop QtCreator.desktop
```

You might not think that you would normally want to list multiple things at once, but it is a feature people use all the time with wild card characters. If you put a * into a name, the system will replace it with all the files or directories that match if the * is replaced with zero or more characters. Here is an example of that usage.

```
mlewis@mlewis-laptop:~$ ls /vmmlinuz*
/vmmlinuz /vmmlinuz.old
```