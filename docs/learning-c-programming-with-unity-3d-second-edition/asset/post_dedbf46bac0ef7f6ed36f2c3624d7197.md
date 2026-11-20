
Clicking on the little box in the number column will collapse the comment into a single line. This feature comes in most of the modern IDEs meant for writing in C#. This feature is also handy when you're rewriting large segments of code, in that it reduces any distractions.

```csharp
void FunctionsCanFold()
{
    int someInt = 0;
    while( someInt < /*10*/ 100)
    {
        someInt++;
    }
}
```

We can collapse many blocks of code into a single line. If you look at the line numbering following the Update() function you'll see the numbers jump from 79 to 93. This process of collapsing has hidden three lines of code; moreover, this feature will be particularly handy when you need to see two different functions which might have a great deal of code between them.

```csharp
void FunctionsCanFold()...
/* clicking on the (+) in the left margin next
 * to the function above will turn the function into
 * void FunctionsCanFold()[...]
 */
```

This also works for any instance where the opening curly brace { is followed by the closing curly brace }. This folds the for statement into a more compact form, so we don't have to look at what it's doing. This allows us to focus on the code block we're most interested in focusing on.

A special type of comment is the region. This uses the # character followed by the word region to create a foldable area of text. The words following the start of a region indicate a starting point of a foldable area of text.

```csharp
#region Special Area of Interest
void SomeFunction()
{
    // doing things in area of interest
}
int SomeInt = 0;
class SomeClass
{
    int SomeClassesInt = 1;
}
#endregion
```

The end of the region is indicated by #endregion to close off the foldable text area. When the region is folded the first line of text remains visible to identify the folded region's content.

![](img/c2d973d966e3bd0374c67db0671bafd0_130_0.png)

Regions can also have other regions within them. Visual Studio will help highlight hierarchies of regions when you leave the cursor on one of the beginnings or ends of the region.

```csharp
#region Special Area of Interest
void SomeFunction()
{
    // doing things in area of interest
}
int SomeInt = 0;
#region Sub Section in the area
class SomeClass
{
    int SomeClassesInt = 1;
}
#endregion
#endregion
```

A large C# file can be made a bit easier to navigate by adding regions. These are intended to help collapse groups of functions or variables to make other parts of the same file easier to read. To focus on a smaller section of code it's often useful to create regions to hide away sections you're less interested in.

```csharp
#region Special Area of Interest
void SomeFunction()
{
    // doing things in area of interest
}
int SomeInt = 0;
#region Sub Section in the area
#endregion
```

Often regions are set up around parts of a class that serve a specific function. This affords the engineer a clever and elegant way to help organize code. In a way, the fuzzy organizational skills of a good programmer are expressed through comments, regions and function grouping.

The code examples for this book have regions to delineate sections of code for each chapter.

## 3.15.3 Summary Comments

```csharp
/// <summary>
/// A Vector3 function of my own!
/// </summary>
/// <param name="v1"></param>
/// <param name="v2"></param>
/// <param name="v3"></param>
private void Vector3(float v1, float v2, float v3)
{
    //?
    /* uncomment the ? above to see the error
    * produced in the book.
    */
}
```

If you type in three slashes (///) over a function, Visual Studio will automatically add in a summary comment. Like the other comments the summary comments are also collapsible. Visual Studio also recognizes many different forms of comment tags.

![](img/c2d973d966e3bd0374c67db0671bafd0_132_0.png)

When you add in a < the above automatic code completion pop-up dialog appears. You can add in description examples or other tags. This feature of Visual Studio demonstrates how important comments are in a well-written source file. Comments and comment tags have many different options. To avoid writing the rest of this book about comments I'll leave experimenting with the comment tags to you. They are important, but not essential, to learning how C# works.

## 3.15.4 Navigating in Code

![](img/c2d973d966e3bd0374c67db0671bafd0_132_1.png)

There are also clever ways to get around in a source file. Up at the top of the panel in Visual Studio is a handy drop-down menu which has a list item for every function in the class. You'll also notice an icon next to each listing.

Add in a public keyword before the void MyPublicMethod() function and the lock icon goes away. This indicates that the CleverComments() function is public. Selecting the item jumps the cursor to the beginning of the function. This comes in particularly handy when dealing with large source files which might have many different functions in them.

![](img/c2d973d966e3bd0374c67db0671bafd0_132_2.png)

## 3.15.5 What We've Learned

Comments are a necessary part of any good source file. Available online tools will parse your source files, find summary comments, and generate an entire website documenting your code. Organized code and comments are parts of your code style. The more organized your code is the more readable it becomes.

```csharp
public class Comments
{
    Chapter 3.15 Comments
    Chapter 3.15.1 LineNumbers
    Chapter 3.15.2 Code Folding
    Chapter 3.15.3 Summary Comments
    Chapter 3.15.4 Navigating in Code
}
```

When you've written several dozen different C# files you'll find that code written months ago might look alien. I often find myself thinking to myself “What was I thinking when I wrote this?” when I open a file from many months before.

In these cases, I hope I wrote in detailed comments, leaving myself at least some clue as to what was going on to lead to the code that has been written; Usually, however, I haven't and I need to read through the rest of my code to come up with an understanding of what was going on.

It's time to get back to Unity 3D and start writing something more interesting than comments. We spent a great deal of time in this chapter writing things that are ignored by the computer. It's time to get to writing code that matters.

## 3.16 Leveling Up: Moving on to Basics

At this point we've looked at the components that make up C#. We should be able to look at code and identify the different tokens and roughly what they do. The ; is a separator token which ends a code statement. Likewise, we should understand that : and a ; have different roles in code and cannot be used interchangeably.

Variables have a type, and this type determines how the variable can be used. We should also know that different types cannot interact without explicit conversions between them. Converting between different types can result in loss of data, and thus we should be mindful when doing so.

When we look at a statement, we should be able to identify the different tokens which the statement is composed of. In a statement like `int a = 6;` we should be able to see that we're using five different tokens.

What the different tokens are used for may not be clear, but that information will be presented as we continue. Learning a programming language is just as involved as learning any other language. Just like any language has grammar and vocabulary, C# has syntax, keywords, and structure.

### 3.16.1 Git Revision History

Using Git to save the history of a file is its main strength. With every commit and push you create a new checkpoint for the files updated with the commit. The changes don't need to include every file affected in the commit.

With the Git Bash open you can browse the history of each file. The revisions for the README.md file can be seen with

```
git log README.md
```

The command prints out a commit followed by a long hash value followed by the author, date, and comment from the commit. If there are a lot of commits then using:

```
git log --oneline README.md
```

will produce an easier to read history of the file. The shorter hash also makes it easier to pick a version of the file.

```
git checkout 38cd1c9 README.md
```

This will revert the README.md to its initial commit version. Open the file in a text file to confirm.

```
git status
```

```
alexokita@Buggy MINGW64 ~/Documents/BookContents (master)
$ git status
On branch master
Your branch is up to date with 'origin/master'.
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

	modified:   README.md
```

```
alexokita@Buggy MINGW64 ~/Documents/BookContents (master)
$
```

This will show the status of the README.md as modified. To get the latest version of the README.md file again use:

```
git checkout HEAD README.md
```

The file will be back to the latest version checked in. Git log and checkout are simple commands to remember. With the add commit and push commands you'll be able to keep track of your files and see what's changed between revisions. Git is great!
