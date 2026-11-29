
## 5.4.5 File I/O

As stated at the beginning of this chapter, one of the most useful reasons for server-side web programming is that it allows you to access resources on the server. One of the most useful resources that can reside on a server is its files. In this section we’ll discuss how to open, read and write files. PHP has many functions for accessing the server’s file system, listed in Table 5.23.

| Function | Description |
| :--- | :--- |
| chmod(f, mode), chgrp(f, group), chown(f, owner) | change file's permissions, group, or owner |
| copy(src, dst) | copy a file to another location |
| disk_free_space(dir) | number of bytes available on given file system |
| file(f) file(f, flags) | returns lines of given file as an array of strings (use FILE_IGNORE_NEW_LINES to strip \n) |
| file_exists(f) | returns TRUE if the given file is found |
| file_get_contents(f) | returns the text of a given file as a string |
| file_put_contents(f, text) file_put_contents(f, text, flags) | writes text into a file, replacing prior contents (use FILE_APPEND flag to append instead) |
| glob(pattern) | returns array of file names that match the pattern |
| filemtime(f) | integer timestamp of file's last modification time |
| fileperms(f) | octal integer for file's permissions |
| filesize(f) | returns size of given file as an int |
| is_dir(f) | returns TRUE if file is found and is a directory |
| is_readable(f), is_writable(f) | returns TRUE if file can be read/written |
| mkdir(dir) mkdir(dir, perms, recursive) | create a new directory |
| rename(src, dst) | rename a file to a new name |
| rmdir(dir) | remove a directory (must be empty) |
| scandir(dir) | returns array of all file names in directory |
| unlink(f) | delete a file |

Table 5.23 File I/O functions

You can get a lot of mileage out of file_get_contents, which accepts a file path string as a parameter and returns the file’s contents as a string. (If the file doesn’t exist, an empty string is returned and a warning is issued.) To read and output the contents of example.txt, you could write:

```
print file_get_contents("example.txt");
```

(If you’re printing the file’s contents in a web page, the browser will mangle the whitespace and line breaks in the file unless you enclose it in a pre block or otherwise preserve the whitespace.)

File commands issue warnings when the file is missing, unable to be read, or other problems occur. By default these warnings show as bolded error messages in the HTML output of your page. If you don't want a given command to display any errors or warnings while it is executing, you can precede that command by an @ sign, which will suppress the messages. For example:

```php
$text = @file_get_contents("example.txt"); # will not print any warnings
print $text;
```

You can write into a file using file_put_contents, which accepts a file name and a string as parameters and writes the string to the file, overwriting any previous contents. (If the file did not previously exist, it is created.) The function in Example 5.65 reverses the order of the lines in a file.

```php
# Reverses the order of the lines in the file with the given name.
function reverse_lines($filename) {
    $text = file_get_contents($filename);
    $lines = explode("\n", $text);
    $lines = array_reverse($lines);
    $text = implode("\n", $lines);
    file_put_contents($filename, $text);
}
```

### Example 5.65 Reading and writing a file

The reverse_lines function in Example 5.65 illustrates a useful pattern, reading a file and splitting it into an array of lines with explode, then manipulating those lines. If you prefer, there is another function named file that accepts a file name and returns an array of strings representing the lines of that file. A more concise version of the reverse_lines function is shown in Example 5.66.

```php
function reverse_lines($filename) {
    $lines = file($filename);
    $lines = array_reverse($lines);
    file_put_contents($filename, implode("", $lines));
}
```

### Example 5.66 Reading and writing a file (condensed)

One minor nuisance to remember about file is that it returns the lines with their ending \n line breaks still attached. You may need to strip these off depending on what kind of program you're writing. You can call file(filename, FILE_IGNORE_NEW_LINES) to strip them off.

A concrete example can help to illustrate the difference between the file_get_contents and file functions. Suppose the file example.txt has been placed in the same directory as our PHP program. Table 5.24 summarizes the values returned by calling each function on the file. The file_get_contents call returns the entire file's contents as a large string, while file returns an array containing 5 elements, one for each line of the file.

| file contents | file_get_contents | file |
|---|---|---|
| Hello how are you? | "Hello\n how are\nyou?\n\n I'm fine\n" | array( "Hello\n", "how are\n", "you?\n", "\n", "I'm fine\n" ) |

Table 5.24 Comparison of file functions

The code in Example 5.67 counts the number of blank lines in a file. Notice that we can directly use the result of the file function inside the foreach loop header because file returns an array.

```php
# Returns how many lines in this file are empty or just spaces.
function count_blank_lines($filename) {
    $count = 0;
    foreach (file($filename) as $line) {
        if (strlen(trim($line)) == 0) {
            $count++;
        }
    }
    return $count;
}
```

### Example 5.67 Counting blank lines

## Examining Directories

The examples shown previously processed particular files with known names, but sometimes you want to process all files in a directory, or search for a file with an approximate file name. In such cases you'll want to use PHP's directory-reading functions. The most generally useful of these is scandir, which accepts a directory name as a parameter and returns an array of the names of all files in that directory. Example 5.68 demonstrates how to use scandir.

```php
$folder = "images";
$files = scandir($folder);
foreach ($files as $file) {
    print "I found an image: $folder/$file\n";
}
```

### Example 5.68 The scandir function

For example, if the folder images contains three images named huey.jpg, dewey.jpg, and louie.jpg, the above function would produce the following output:

I found an image: images/.
I found an image: images/..
I found an image: images/dewey.jpg
I found an image: images/huey.jpg
I found an image: images/louie.jpg

Annoyingly, the current directory (represented as ".") and its parent directory (represented as "..") are always included in the array of results returned by scandir. You almost never actually want to process these results, so you'll need to skip them in your code. Example 5.69 shows a new version of the prior example's code that contains this fix.

```php
$folder = "images";
$files = scandir($folder);
foreach ($files as $file) {
    if ($file != "." && $file != "..") {
        print "I found an image: $folder/$file\n";
    }
}
```

### Example 5.69 The scandir function (filtered)

If you want to process a particular subset of the files in a directory, instead of `scandir` you can use another function named `glob`. A `glob` is a string specifying a set of files. A glob can contain * wildcards to match a set of files. For example, `*.mp3` matches all files with the `.mp3` extension, and `journal*.d*` matches all files whose names start with the word "journal" and whose extensions begin with "d", such as `journal2009.doc` and `journalism.dat`.

Earlier in this chapter we wrote a function `reverse_lines()` that reversed the order of lines in a file. The code in Example 5.70 would reverse the order of lines of all `.txt` files in the current directory.

```php
foreach (glob("*.txt") as $filename) {
    reverse_lines($filename);
}
```

### Example 5.70 The glob function

A common use of scandir is to obtain a list of files in a particular directory. For example, the call scandir("data") returns an array of all files in the data/ subdirectory of the current directory. However, the code in Example 5.71 does not correctly count the lines of the files in this directory. Can you spot the mistake? The code produces a bunch of warnings and outputs that there were 0 total lines. The bug is subtle; an incorrect parameter is passed to the file function.

### Common Error

Omitting a directory name when opening file

```php
foreach (scandir("data") as $filename) {
    $count = 0;    # count total lines in all
    if ($filename != "." && $filename != "..") { # files in data/ directory
        $count += count(file($filename));    # (does not work)
    }
}
print "$count total lines in all files.\n";
```

### Example 5.71 Common error: Omitted directory name

Suppose that the data directory contains files named example1.txt and example2.txt. The call to scandir("data") returns an array containing four elements: (".", "..", "example1.txt", "example2.txt"). But when we try to open each element with file and count its lines, we have specified only the file name, not the directory. There is no file named example1.txt in the current directory, calling file("example1.txt") would fail.

We should instead call file("data/example1.txt") to open this file. In other words, we must attach the directory name we're scanning as a prefix when opening any files in that directory. Example 5.72 shows the corrected code. Notice how we include data/ before the filename.

```php
foreach (scandir("data") as $filename) {
    $count = 0;    # count total lines in all
    if ($filename != "." && $filename != "..") { # files in data/ directory
        $count += count(file("data/$filename")); # (fixed)
    }
}
print "$count total lines in all files.\n";
```

### Example 5.72 Corrected error with directory name

The glob function doesn't have this problem. If you instead call glob("data/*"), you get complete relative path strings such as "data/example1.txt" in the returned array.
