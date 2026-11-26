```
path = replace(path, "../", "");
```

results in inputs of the form ".../.../" being converted to ".../.". Attempting to strip out ".../" and "./" using the following sequence of calls:

```
path = replace(path, "../", "");
path = replace(path, "./", "");
```

results in input of the form ".../.../.../.../" being converted to ".../.".

A uniform resource locator (URL) may contain a host and a path name, for example:

```
http://host.name/path/name/file
```

Many Web servers use the operating system to resolve the path name. The problem in this case is that "." and ".." can be embedded in a URL. Relative path names also work, as do hard links and symbolic links, which are described later in this section.

# ## Equivalence Errors

Path equivalence vulnerabilities occur when an attacker provides a different but equivalent name for a resource to bypass security checks. There are numerous ways to do this, many of which are frequently overlooked. For example, a trailing file separation character on a path name could bypass access rules that don't expect this character, causing a server to provide the file when it normally would not.

The EServ password-protected file access vulnerability (CVE-2002-0112) is the result of an equivalence error. This vulnerability allows an attacker to construct a Web request that is capable of accessing the contents of a protected directory on the Web server by including the special file name "." in the URL:

```
http://host./admin/
```

which is functionally equivalent to

```
http://host/admin/
```

but which, unfortunately in this case, circumvents validation.

Another large class of equivalence errors comes from case sensitivity issues. For example, the Macintosh HFS+ is case insensitive, so

```
/home/PRIVATE == /home/private
```

Unfortunately, the Apache directory access control is case sensitive, as it is designed for UFS (CAN-2001-0766), so that

```
/home/PRIVATE != /home/private
```

This is a good example of an equivalence error that occurs because the developers assumed a particular operating system and file system and hadn't considered other operating environments. A similar equivalence error involves Apple file system forks. HFS and HFS+ are the traditional file systems on Apple computers. In HFS, data and resource forks are used to store information about a file. The data fork provides the contents of the file, and the resource fork stores metadata such as file type. Resource forks are accessed in the file system as

```
sample.txt/..namedfork/rsrc
```

Data forks are accessed in the file system as

```
sample.txt/..namedfork/data
```

This string is equivalent to sample.txt and can be used to bypass access control on operating systems that recognize data forks. For example, CVE-2004-1084 describes a vulnerability for Apache running on an Apple HFS+ file system where a remote attacker may be able to directly access file data or resource fork contents. This might allow an attacker, for example, to read the source code of PHP, Perl, and other programs written in server-side scripting languages, resulting in unauthorized information disclosure.

Other equivalence errors include leading or trailing white space, leading or trailing file separation characters, internal spaces (for example, file Name), or asterisk wildcard (for example, pathname*).

# ## Symbolic Links

Symbolic links are a convenient solution to file sharing. Symbolic links are frequently referred to as "symlinks" after the POSIX symlink() system call. Creating a symlink creates a new file with a unique i-node. Symlinks are special files that