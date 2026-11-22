
## IN THE REAL WORLD

This particular application is silly and pointless, but the ability to replace all occurrences of one string with another in a text file is useful in a variety of circumstances. For example, you could replace every occurrence of the left brace (<) character in an HTML document with the &lt; sequence. This results in a source code listing that’s directly viewable on the browser. You might use such technology for form letters, taking information in a text template and replacing it with values pulled from the user or another file.

## WORKING WITH DIRECTORY INFORMATION

When you are working with file systems, you often need to work with the directory structure that contains the files. PHP contains several commands that assist in directory manipulation.

### Introducing the imageIndex.php Program

The imageIndex.php program featured in Figure 6.8 is a simple utility that generates an index of all .jpg and .gif image files in a particular directory.

Anytime the user clicks a thumbnail, a full version of the image is displayed. The techniques that display the images can be used to get selected file sets from any directory. The imageIndex.php program automatically generates a thumbnail page based on all the image files in a particular directory.

```php
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>imageIndex</title>
</head>
<body>
<?php
// image index
// generates an index file containing all images in a particular directory
//point to whatever directory you wish to index.
//index will be written to this directory as imageindex.html
$dirName = "./pics";
$dp = opendir($dirName);
chdir($dirName);

//add all files in directory to $theFiles array
$currentFile = "";
while ($currentFile !== false){
    $currentFile = readdir($dp);
    $theFiles[] = $currentFile;
} // end while

//extract gif and jpg images
$imageFiles = preg_grep("/jpg|gif/", $theFiles);

$output = <<<HERE
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>imageindex</title>
</head>
<body>
<div>
HERE;

foreach ($imageFiles as $currentFile){
    $output .= <<<HERE
<a href = "$currentFile">
<img src = "$currentFile"
    height = "50"
    width = "50"
    alt = "$currentFile" />
</a>

HERE;
} // end foreach
$output .= <<<HERE
<div>
</body>
</html>
HERE;

//save the index to the local file system
$fp = fopen("imageIndex.html", "w");
fputs ($fp, $output);
fclose($fp);
//readFile("imageIndex.html");

print <<<HERE
<p>
<a href = "$dirName/imageIndex.html">
image index
</a>
</p>

HERE;
?>
</body>
</html>
```

![](img/0491b556bd59d854a92ff3f00714cc3a_239_0.png)

**FIGURE 6.8**
This program creates a thumbnail index of all images in a given directory.

### Creating a Directory Handle with opendir()

Of course, directory operations focus on a particular directory. It's smart to store a directory name in a variable for easy changing, as directory conventions change when you migrate your programs to different systems. In the ImageIndex program, I stored the target directory in a variable called $dirName. You can store the directory as a relative reference (in which case it is located in reference to the current program's directory) or as an absolute reference (in the current file system).

### Getting a List of Files with readdir()

The readdir() function reads a file from a valid directory pointer. Each time you call the readdir() function, it returns the name of the next file it finds, until no files are left. When the function has run out of files, it returns the value FALSE.

I find it useful to store all the directory files in an array, so I usually loop like this:

```php
//add all files in directory to $theFiles array
$currentFile = "";
while ($currentFile != false){
$currentFile = readdir($dp);
$theFiles[] = $currentFile;
} // end while
```

This loop keeps going until the `$currentFile` variable is FALSE, which happens when no files are left in the directory. Each time through the loop, it uses the `readdir()` function to load a new value into `$currentFile`, then adds the value of `$currentFile` to the `$theFiles` array. When I assign a value to an array without specifying the index, the item is simply placed at the next available index value. Loading an array in PHP is easy this way.

The special `!==` operator is a little different from the comparison operators you have seen before. Here it prevents a very specific type of error. It’s possible that the user might have a file actually called “false” in the directory. If that’s the case, the more normal condition `$currentFile == “false”` would give a strange result, because PHP could confuse a file named “false” with the actual literal value `false`. The `!==` operator specifies a comparison between actual objects rather than values, and it works correctly in this particular odd circumstance.

### Selecting Particular Files with preg_grep()

Once all the files from a particular directory are stored in an array, you often want to work with a subset of those files. In this particular case, I’m interested in graphic files, which end with the characters `gif` or `jpg`.

The oddly named `preg_grep()` function is perfect for this task. It borrows some clever ideas from UNIX shells and the Perl programming language. Grep (Generalized Regular Expression Parser) is the name of a UNIX command that filters files according to a pattern. `preg` indicates that this form of `grep` uses Perl-style regular expressions. Regardless of the funny name, the function is very handy.

If you look back at the code in ImageIndex.php, you see this line:

```php
$imageFiles = preg_grep('/jpg|gif/', $theFiles);
```

This code selects all the files that end with `jpg` or `gif` and copies them to another array called `$imageFiles`.

### Using Basic Regular Expressions

While it’s possible to use string-manipulation functions to determine which files to copy to the new array, you might want to work with string data in a more detailed way. In this particular situation, I want all the files with `gif` or `jpg` in them. Comparing for two possible values with normal string manipulations isn’t easy. Also, I didn’t want any filename containing these two values, but only those filenames that end with `gif` or `jpg`. Regular expressions are a special convention often used to handle exactly this kind of situation, and much more.

Table 6.2 summarizes the main regular expression elements.

| Operator | Description | Sample Pattern | Matches | Doesn't Match |
| :--- | :--- | :--- | :--- | :--- |
| . | any character but newline | . | e | \n |
| ^ | beginning of string | ^a | apple | banana |
| $ | end of string | a$ | banana | apple |
| [characters] | any characters in braces | [abcABC] | a | d |
| [char range] | describe range of characters | [a-zA-Z] | r | 9 |
| \d | any digit | \d{3}-\d{4} | 123-4567 | the-thing |
| \b | word boundary | \bthe\b | the | theater |
| + | one or more occurrences of preceding character | \d+ | 1234 | text |
| * | zero or more occurrences of preceding character | [a-zA-Z]\d* | a5 | a |
| (\d+) | repeat preceding character that many times | \d{3}-\d{4} | 123-4567 | 999-99-9999 |
| \| | or operator | apple\|banana | apple, banana | peach |
| (pattern segment) | store results in pattern memory returned with numeric code | (.+).*\/$ | gig, blah (any word that starts and ends with same letter) | |

To illustrate, I explain how the "/jpg$|gif$/" expression works. The expression matches on any string that ends with jpg or gif.

- Slashes usually mark the beginning and end of regular expressions. The first and last characters of the expression are these slashes.
- The pipe (|) character indicates or, so I’m looking for jpg or gif.
- The dollar sign ($) indicates the end of a string in the context of regular expressions, so jpg$ only matches on the value jpg if it’s at the end of a string.
- Note that case is important here, so JPG won’t be matched.

Regular expressions are extremely powerful if a bit cryptic. PHP supports a number of special functions that use regular expressions in addition to preg_grep. Look in the online Help under “Regular Expression Functions—Perl compatible” for a list of these functions as well as details on how regular expressions work in PHP. If you find regular expressions baffling, you can usually find a string-manipulation function (or two) that does the same general job.

### Storing the Output

Once the $imageFiles array is completed, the program uses the data to build an HTML index of all images and stores that data to a file. Since it’s been a bit since you’ve seen that code, I reproduced a piece of it here:

```php
foreach ($imageFiles as $currentFile){
    $output .= <<<HERE
    <a href = "$currentFile">
    <img src = "$currentFile"
        height = "50"
        width = "50"
        alt = "$currentFile" />
    </a>

    HERE;
} // end foreach

$output .= <<<HERE
</div>
</body>
</html>
```
