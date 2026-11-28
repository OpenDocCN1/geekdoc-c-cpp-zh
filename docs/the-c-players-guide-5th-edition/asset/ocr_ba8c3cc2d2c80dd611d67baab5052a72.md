The Trim, TrimStart, and TrimEnd methods allow you to slice off unnecessary characters at the beginning and end of Trim. The string " Hello" has an undesirable space character before it. " Hello".Trim() will produce a string without the space. It removes all whitespace from the beginning and end of a word. TrimStart and TrimEnd only trim the named side. If you want to remove another character, you can use "$Hello".Trim('$'). Remember that these produce new strings with the requested modification. They do not change the original string. Strings are immutable.

The Replace method lets you find a bit of text within another and replace it with something else. For example, if we want to turn all commas in a name to the `x` character, we could do this: `name = name.Replace(",", "x");` "Bond, James" becomes "Bondx James", which our parsing code can safely handle.

The Join method combines multiple items separated by some special string or character. We could used this when converting Score objects to strings: `string.Join("|", score.Name, score.Points, score.Level);` This method uses the `params` keyword for its second argument.

# FILE SYSTEM MANIPULATION

Aside from reading and writing files, the `File`, `Path`, and `Directory` class has a handful of other methods for doing file system manipulation. Let's look at those.

File has methods for copying files, moving files, and deleting files. These are all pretty self-explanatory:

```
File.Copy("Scores.csv", "Scores-Backup.csv");
File.Move("Scores.csv", "Backup/Scores.csv");
File.Delete("Scores.csv");
```

# The Directory Class

What `File` does for files, `Directory` does for directories. (The words `directory` and `folder` are synonyms.) For example, these methods move, create, and delete a directory:

```
Directory.Move("Settings", "BackupSettings");
Directory.CreateDirectory("Settings2");
Directory.Delete("Settings2");
```

Delete requires that the directory be empty before deleting it. Otherwise, it results in an exception (`System.IO.IOException`). You could write code to remove every file in a directory yourself, but there is also an overload that allows you to force the deletion of everything inside it:

```
Directory.Delete("Settings2", true); // Careful!
```

> This can be extremely dangerous. You can delete entire file systems instantly with a poorly written Directory.Delete. Use it with extreme caution!

Directory also has several methods for exploring the contents of a directory. The names of these methods depend on whether you want results in a `string[]` (names start with `Get`) or an `IEnumerable<string>` (names start with `Enumerate`). The names also depend on whether you want files (names end with `Files`), subdirectories (names end with