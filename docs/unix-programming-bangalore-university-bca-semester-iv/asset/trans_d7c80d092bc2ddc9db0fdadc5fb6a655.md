

## EXIT STATUS

The $? variable represents the exit status of the previous command.

Exit status is a numerical value returned by every command upon its completion. As a rule, most commands return an exit status of 0 if they were successful, and 1 if they were unsuccessful.

Some commands return additional exit statuses for particular reasons. For example, some commands differentiate between kinds of errors and will return various exit values depending on the specific type of failure.

Following is the example of successful command:

```
[amrood]$./test.sh Zara Ali
File Name : ./test.sh
First Parameter : Zara
Second Parameter : Ali
Quoted Values: Zara Ali
Quoted Values: Zara Ali
Total Number of Parameters : 2
[amrood]$echo $?
0
[amrood]$
```

## UNIX - SHELL SUBSTITUTIONS

### What is Substitution?

The shell performs substitution when it encounters an expression that contains one or more special characters.

Following is the example, while printing value of the variable its substituted by its value. Same time "\n" is substituted by a new line:

```
#!/bin/sh
a=10
echo -e "Value of a is $a \n"
```

This would produce following result. Here -e option enables interpretation of backslash escapes.

```
Value of a is 10
```

Here is the result without -e option:

```
Value of a is 10\n
```

Here are following escape sequences which can be used in echo command:

| Escape | Description |
|--------|-------------|
| \ | backslash |
| \a | alert (BEL) |
| \b | backspace |
| \c | suppress trailing newline |
| \f | form feed |
| \n | new line |
| \r | carriage return |
| \t | horizontal tab |
| \v | vertical tab |

You can use -E option to disable interpretation of backslash escapes (default).

You can use -n option to disable insertion of new line.

## COMMAND SUBSTITUTION

Command substitution is the mechanism by which the shell performs a given set of commands and then substitutes their output in the place of the commands.

### Syntax:

The command substitution is performed when a command is given as:

```
`command`
```

When performing command substitution make sure that you are using the backquote, not the single quote character.

### Example:

Command substitution is generally used to assign the output of a command to a variable. Each of the following examples demonstrate command substitution:

```
#!/bin/sh
DATE=`date`
echo "Date is $DATE"
USERS=`who | wc -l`
echo "Logged in user are $USERS"
UP=`date ; uptime`
echo "Uptime is $UP"
```

This will produce following result:

```
Date is Thu Jul 2 03:59:57 MST 2009
Logged in user are 1
Uptime is Thu Jul 2 03:59:57 MST 2009
03:59:57 up 20 days, 14:03, 1 user, load avg: 0.13, 0.07, 0.15
```

## VARIABLE SUBSTITUTION

Variable substitution enables the shell programmer to manipulate the value of a variable based on its state.

Here is the following table for all the possible substitutions:

| Form | Description |
|------|-------------|
| ${var} | Substitute the value of var. |
| ${var:-word} | If var is null or unset, word is substituted for var. The value of var does not change. |
| ${var:=word} | If var is null or unset, var is set to the value of word. |
| ${var:?message} | If var is null or unset, message is printed to standard error. This checks that variables are set correctly. |
| ${var:+word} | If var is set, word is substituted for var. The value of var does not change. |

### Example:

Following is the example to show various states of the above substitution:

```
#!/bin/sh
echo ${var:-"Variable is not set"}
echo "1 - Value of var is ${var}"
echo ${var:="Variable is not set"}
echo "2 - Value of var is ${var}"
unset var
echo ${var:+="This is default value"}
echo "3 - Value of var is $var"
var="Prefix"
echo ${var:+="This is default value"}
echo "4 - Value of var is $var"
echo ${var:?"Print this message"}
echo "5 - Value of var is ${var}"
```

This would produce following result:

```
Variable is not set
1 - Value of var is
Variable is not set
2 - Value of var is Variable is not set
3 - Value of var is
This is default value
4 - Value of var is Prefix
Prefix
5 - Value of var is Prefix
```

## UNIX - SHELL QUOTING MECHANISMS

### The Metacharacters

Unix Shell provides various metacharacters which have special meaning while using them in any Shell Script and causes termination of a word unless quoted.

For example ? matches with a single character while listing files in a directory and an * would match more than one characters. Here is a list of most of the shell special characters (also called metacharacters):

```
`* ? [ ] " ' \ $ ; & ( ) | ^ <> new-line space tab`
```

A character may be quoted (i.e., made to stand for itself) by preceding it with a \.

### Example:

Following is the example which show how to print a * or a ?:

```
#!/bin/sh
echo Hello; Word
```

This would produce following result.

```
Hello
./test.sh: line 2: Word: command not found
shell returned 127
```

Now let us try using a quoted character:

```
#!/bin/sh
echo Hello\; Word
```

This would produce following result:

```
Hello; Word
```

The $ sign is one of the metacharacters, so it must be quoted to avoid special handling by the shell:

```
#!/bin/sh
echo "I have \$1200"
```

This would produce following result:

```
I have $1200
```

There are following four forms of quotings:

| Quoting | Description |
|-------|-------------|
| Single quote | All special characters between these quotes lose their special meaning. |
| Double quote | Most special characters between these quotes lose their special meaning with these exceptions:<br>• $<br>• ` <br>• \$<br>• \`<br>• \"<br>• \\ |
| Backslash | Any character immediately following the backslash loses its special meaning. |
| Back Quote | Anything in between back quotes would be treated as a command and would be executed. |

### The Single Quotes

Consider an echo command that contains many special shell characters:
echo -<$1500.**>; (update)? [y|n]

Putting a backslash in front of each special character is tedious and makes the line difficult to read:
echo \<.\$1500.\*\/*\>; \(update\?\) \[y\|n\]

There is an easy way to quote a large group of characters. Put a single quote ( ' )
at the beginning and at the end of the string:
echo '<$1500.**>; (update)? [y|n]'

Any characters within single quotes are quoted just as if a backslash is in front
of each character. So now this echo command displays properly.

If a single quote appears within a string to be output, you should not put the
whole string within single quotes instead you would precede that using a backslash
(\) as follows:

echo 'It\'s Shell Programming'

### The Double Quotes

Try to execute the following shell script. This shell script makes use of single quote:

```
VAR=ZARA
echo '$VAR owes <$1500.**>; [ as of (`date +%m/%d`) ]'
```

This would produce following result:

```
$VAR owes <$1500.**>; [ as of (`date +%m/%d`) ]
```

So this is not what you wanted to display. It is obvious that single quotes prevent variable substitution. If you want to substitute variable values and to make invert command work as expected then you would need to put your commands in double quotes as follows:

```
VAR=ZARA
echo "$VAR owes <$1500.**>; [ as of (`date +%m/%d`) ]"
```

Now this would produce result:

```
ZARA owes <$1500.**>; [ as of (07/02) ]
```

Double quotes take away the special meaning of all characters except the following:

- $ for parameter substitution.
- Backquotes for command substitution.
- \$ to enable literal dollar signs.
- ` to enable literal backquotes.
- \" to enable embedded double quotes.
- \\ to enable embedded backslashes.
- All other \\ characters are literal (not special).

Any characters within single quotes are quoted just as if a backslash is in front of each character. So now this echo command displays properly.

If a single quote appears within a string to be output, you should not put the whole string within single quotes instead you would precede that using a backslash (\) as follows:

```
echo 'It\'s Shell Programming'
```

### The Back Quotes

Putting any Shell command in between back quotes would execute the command

