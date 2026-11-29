
| Command | Description |
|---|---|
| U | Restore the current line to the state it was in before the cursor entered the line. |
| u | Undo the last change to the file. Typing 'u' again will re-do the change. |
| J | Join the current line with the next one. A count joins that many lines. |
| :f | Displays current position in the file in % and file name, total number of file. |
| :f filename | Renames current file to filename. |
| :w filename | Write to file filename. |
| :e filename | Opens another file with filename. |
| :cd dirname | Changes current working directory to dirname. |
| :e # | Use to toggle between two opened files. |
| :n | In case you open multiple files using vi, use :n to go to next file in the series. |
| :p | In case you open multiple files using vi, use :p to go to previous file in the series. |
| :N | In case you open multiple files using vi, use :N to go to previous file in the series. |
| :r file | Reads file and inserts it after current line |
| :nr file | Reads file and inserts it after line n. |

## WORD AND CHARACTER SEARCHING

The vi editor has two kinds of searches: string and character. For a string search, the / and ? commands are used. When you start these commands, the command just typed will be shown on the bottom line, where you type the particular string to look for.

These two commands differ only in the direction where the search takes place:

- The / command searches forwards (downwards) in the file.
- The ? command searches backwards (upwards) in the file.

The n and N commands repeat the previous search command in the same or opposite direction, respectively. Some characters have special meanings while using in search command and preceded by a backslash (\ ) to be included as part of the search expression.

| Character | Description |
|---|---|
| ^ | Search at the beginning of the line. (Use at the beginning of a search expression.) |
| . | Matches a single character. |
| * | Matches zero or more of the previous character. |
| $ | End of the line (Use at the end of the search expression.) |
| [ | Starts a set of matching, or non-matching expressions. |
| < | Put in an expression escaped with the backslash to find the ending or beginning of a word. |
| > | See the '<' character description above. |

The character search searches within one line to find a character entered after command. The f and F commands search for a character on the current line only. f searches forwards and F searches backwards and the cursor moves to the position of the found character.

The t and T commands search for a character on the current line only but for t, the cursor moves to the position before the character and T searches the line backwards to the position after the character.

## SET COMMANDS

You can change the look and feel of your vi screen using the following :set commands. To use these commands you have to come in command mode then type :set followed by any of the following options:

| Command | Description |
|---|---|
| :set ic | Ignores case when searching |
| :set ai | Sets autoindent |
| :set noai | To unset autoindent. |
| :set nu | Displays lines with line numbers on the left side. |
| :set sw | Sets the width of a software tabstop. For example you would set a shift width of 4 with this command: :set sw=4 |
| :set ws | If wrapscan is set, if the word is not found at the bottom of the file, it will try to search for it at the beginning. |
| :set wm | If this option has a value greater than zero, the editor will automatically "word wrap". For example, to set the wrap margin to two characters, you would type this :set wm=2 |
| :set ro | Changes file type to "read only" |
| :set term | Prints terminal type |
| :set bf | Discards control characters from input |

## RUNNING COMMANDS

The vi has the capability to run commands from within the editor. To run a command, you only need to go into command mode and type :! command.

For example, if you want to check whether a file exists before you try to save your file to that filename, you can type :! ls and you will see the output of ls on the screen.

When you press any key (or the command's escape sequence), you are returned to your vi session.

## REPLACING TEXT

The substitution command (:s) enables you to quickly replace words or groups of words within your files. Here is the simple syntax:

```
:s/search/replace/g
```

The g stands for globally. The result of this command is that all occurrences on the cursor line are changed.

## Important:

Here are the key points to your success with vi:

- You must be in command mode to use commands. (Press Esc twice at any time to ensure that you are in command mode.)
- You must be careful to use the proper case (capitalization) for all commands.
- You must be in insert mode to enter text.

## THE EXIT COMMAND

The exit command terminates the execution of a shell script whenever required. It need not be given at the end of a script, since the shell script will automatically terminate, once it reaches the end.

exit, without arguments returns a zero(0) value.

When an arguments is given, its value will be returned on execution. A zero value on exit indicates success and a non-zero value indicates failure.

The exit value can be found out using the special variable $?

## UNIX SHELL PROGRAMMING

### UNIX - WHAT IS SHELLS?

The shell provides you with an interface to the UNIX system. It gathers input from you and executes programs based on that input. When a program finishes executing, it displays that program's output.

A shell is an environment in which we can run our commands, programs, and shell scripts. There are different flavors of shells, just as there are different flavors of operating systems. Each flavor of shell has its own set of recognized commands and functions.

The shell is a type of program called an interpreter. An interpreter operates in a simple loop: It accepts a command, interprets the command, executes the command, and then waits for another command. The shell displays a "prompt," to notify you that it is ready to accept your command.

The shell recognizes a limited set of commands, and you must give commands to the shell in a way that it understands: Each shell command consists of a command name, followed by command options (if any are desired) and command arguments (if any are desired). The command name, options, and arguments, are separated by blank space.

### Shell Prompt

The prompt, $, which is called command prompt, is issued by the shell. While the prompt is displayed, you can type a command.

The shell reads your input after you press Enter. It determines the command you want to execute by looking at the first word of your input. A word is an unbroken set of characters. Spaces and tabs separate words.

Following is a simple example of date command which displays current date and time:

```
$date
Thu Jun 25 08:30:19 MST 2009
```

You can customize your command prompt using environment variable PS1 explained in Environment tutorial.

### Shell Types:

In UNIX there are two major types of shells:

- 1. The Bourne shell. If you are using a Bourne-type shell, the default prompt is the $ character.
- 2. The C shell. If you are using a C-type shell, the default prompt is the % character. There are again various subcategories for Bourne Shell which are listed as follows:

- Bourne shell ( sh)
- Korn shell ( ksh)
- Bourne Again shell ( bash)
- POSIX shell ( sh)

The different C-type shells follow:

- C shell ( csh)
- TENEX/TOPS C shell ( tcsh)

The original UNIX shell was written in the mid-1970s by Stephen R. Bourne while he was at AT&T Bell Labs in New Jersey.

The Bourne shell was the first shell to appear on UNIX systems, thus it is referred to as "the shell".

The Bourne shell is usually installed as /bin/sh on most versions of UNIX. For this reason, it is the shell of choice for writing scripts to use on several different versions of UNIX.

In this tutorial, we are going to cover most of the Shell concepts based on Bourne Shell.

### SHELL SCRIPTS

The basic concept of a shell script is a list of commands, which are listed in the order of execution. A good shell script will have comments, preceded by a pound sign, #, describing the steps.

There are conditional tests, such as value A is greater than value B, loops allowing us to go through massive amounts of data, files to read and store data, and variables to read and store data, and the script may include functions.

Shell scripts and functions are both interpreted. This means they are not compiled.

We are going to write a many scripts in the next several tutorials. This would be a simple text file in which we would put our all the commands and several other required constructs that tell the shell environment what to do and when to do it.
