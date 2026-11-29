File commands issue warnings when the file is missing, unable to be read, or other problems occur. By default these warnings show as bolded error messages in the HTML output of your page. If you don't want a given command to display any errors or warnings while it is executing, you can precede that command by an @ sign, which will suppress the messages. For example:

```
```php
$text = @file_get_contents("example.txt"); # will not print any warnings
print $text;
```
```

You can write into a file using file_put_contents, which accepts a file name and a string as parameters and writes the string to the file, overwriting any previous contents. (If the file did not previously exist, it is created.) The function in Example 5.65 reverses the order of the lines in a file.

```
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
```

# Example 5.65 Reading and writing a file

The reverse_lines function in Example 5.65 illustrates a useful pattern, reading a file and splitting it into an array of lines with explode, then manipulating those lines. If you prefer, there is another function named file that accepts a file name and returns an array of strings representing the lines of that file. A more concise version of the reverse_lines function is shown in Example 5.66.

```
```php
function reverse_lines($filename) {
    $lines = file($filename);
    $lines = array_reverse($lines);
    file_put_contents($filename, implode("", $lines));
}
```
```

# Example 5.66 Reading and writing a file (condensed)

One minor nuisance to remember about file is that it returns the lines with their ending \n line breaks still attached. You may need to strip these off depending on what kind of program you're writing. You can call file(filename, FILE_IGNORE_NEW_LINES) to strip them off.

A concrete example can help to illustrate the difference between the file_get_contents and file functions. Suppose the file example.txt has been placed in the same directory as our PHP program. Table 5.24 summarizes the values returned by calling each function on the file. The file_get_contents call returns the entire file's contents as a large string, while file returns an array containing 5 elements, one for each line of the file.

| file contents | file_get_contents | file |
|---|---|---|
| Hello how are you? | "Hello\n how are\nyou?\n\n I'm fine\n" | array( "Hello\n", "how are\n", "you?\n", "\n", "I'm fine\n" ) |

# Table 5.24 Comparison of file functions