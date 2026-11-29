
read per
if [ $per -ge 60 ]
then
echo First class
elif [ $per -ge 50 -a $per -lt 60 ]
then
echo second class
elif [ $per -ge 40 -a $per -lt 50 ]
then
echo third class
else
echo Fail.
fi
```

OUTPUT:
Enter percentage of student
69
First class

## USING CASE CONTROL STRUCTURE

### Program 20: SCRIPT TO USE CASE STATEMENT

```
echo Enter a number from 1 to 3:
read num
case $num in
1) echo you entered 1
;;
2) echo you entered 2
;;
3) echo you entered 3
;;
*) echo number should be b/w 1 to 3
;;
esac
```

OUTPUT:
Enter a number from 1 to 3:
2
You entered 2

### Program 21: CASE STATEMENT BY USING SCRIPT ARGUMENTS

```
#!/bin/sh
case $1 in
apple) echo apple is good to get strength
;;
banana) echo banana is good for digestion
;;
orange) echo orange juice is tasty
;;
*) echo you supplied an incorrect argument at command line
;;
esac
```

OUTPUT:
P17 kkk
You supplied an incorrect argument at command line

### Program 22: SCRIPT TO IDENTIFY ENTERED CHARACTER

```
echo Enter any character
read char
case $char in
[a-z]) echo you entered a small case character
;;
[A-Z]) echo you entered a capital letter
;;
[0-9]) echo you entered a digit
;;
?) echo you entered a special symbol
;;
*) echo you entered more than one character
;;
esac
```

OUTPUT:
Enter any character
8
You entered a digit

### Program 23: SCRIPT TO CHECK STARTING CHARACTER OF WORD

```
echo Enter any word
read word
case $word in
[aeiou]*) echo The word begins with a small case vowel
;;
[AEIOU]*) echo The word begins with a capital vowel
;;
*[0-9]) echo The word ends with a digit
;;
???) echo you entered a three lettered word
;;
esac
```

OUTPUT:
Enter any word
avision
The word begins with a small case vowel

### Program 24: SCRIPT TO WORK ON UNIX COMMANDS

```
clear
echo "1. usage of tail command"
echo "2. usage of cmp command"
echo "3. usage of UNIQ command"
echo "4. usage of rm -r command"
printf " enter your choice."
read ch
case $ch in
1) printf "enter no of lines to display."
read line
echo last $line lines of file str3
tail -$line str3;;
2) cmp str3 str4;;
3) cat str3 | sort | uniq;;
4) echo enter subdir name
read subdir
mkdir $subdir
cd $subdir
touch file1 file2
echo current dir is `pwd`
cd ..
if rm -r $subdir
then
echo $subdir removed successfully
fi;;
*) echo invalid choice;;
esac
```

OUTPUT:

- 1. usage of tail command
- 2. usage of cmp command
- 3. usage of UNIQ command
- 4. usage of rm -r command
- enter your choice:1

enter no of lines to display:2
last 2 lines of file str3
jackfruit
banana

## USING WHILE LOOP CONTROL

### Program 25: SHELL SCRIPT TO CALCULATE SI BY USING WHILE LOOP

```
clear
count=1
while [ $count -le 3 ]
do
echo -e "\n enter values of p,n and r \c"
read p n r
si=`echo $p \* $n \* $r / 100 | bc`
echo Simple interest=RS.$si
count=`expr $count + 1`
done
```

OUTPUT:

enter values of p,n and r 10000 5 3
Simple interest=RS.1500
enter values of p,n and r 25000 4 4
Simple interest=RS.4000
enter values of p,n and r 30000 5 3
Simple interest=RS.4500

### Program 26: SCRIPT TO DISPLAY MULTIPLICATION TABLE

```
clear
echo -e "Enter an integer(>0)\n"
i=1
while [ $i -le 10 ]
do
echo " $n * $i = `expr $i \* $n` "
i=`expr $i + 1`
done
```

OUTPUT:

Enter an integer(>0)
5
5 * 1 = 5
5 * 2 = 10
......
5 * 10 = 50

### Program 27: SHELL SCRIPT TO REVERSE A STRING.

```
clear
echo "enter a string"
read str
echo " given string is $str"
len=`expr length $str`
rstr=""
while [ $len -gt 0 ]
do
ch=`echo $str | cut -c $len`
rstr=$rstr$ch
len=`expr $len - 1`
done
echo "the reverse string is" $rstr
```

OUTPUT:

enter a string
nalini
given string is nalini
the reverse string is inilan

### Program 28: SHELL SCRIPT TO DISPLAY FIRST N ODD NUMBERS

```
clear
echo "Enter the value of n"
read n
i=1
while [ $i -le $n ]
do
echo $i
i=`expr $i + 2`
done
```

OUTPUT:

Enter the value of n
10
1
3
5
7
9

### Program 29: TO CALCULATE FACTORIAL OF A NUMBER

```
echo Enter any number:
read n
fact=1
i=1
while [ $i -le $n ]
do
fact=`expr $fact \* $i`
i=`expr $i + 1`
done
echo Factorial of $n is $fact
```

OUTPUT:

Enter any number
4
Factorial of 4 is 24

## USING FOR LOOP

### Program 30: FOR LOOP SIMPLE EXAMPLE

```
clear
for word in list of words
do
echo $word
done
```

OUTPUT:

list
of
words

### Program 31: TO COUNT FILES

```
count=0
for file in *
do
if [ -r $file -a -w $file ]
then
echo "$file file is readable and writeable"
elif [ -w $file ]
then
echo "$file file is only writable"
elif [ -r $file ]
then
echo "$file file is only readable"
elif [ -d $file ]
then
echo "$file is a directory"
fi
count=`expr $count + 1`
read a
done
echo "Total number of files is $count"
```

OUTPUT:

zx file is only readable
zxx file is only readable
zzz1 file is readable and writeable
zzz2 file is only writable
.........
Total number of files is 105

### Program 32: SCRIPT TO SHOW USAGE OF FOR IN

```
clear
for ch in V I V E K A N A N D A
do
echo $ch
done
```

OUTPUT:

V
I
V
E
K
A
N
A
N
D
A

## REVIEW QUESTIONS

### Conceptual Type

- 1. Write for statement.
- 2. What is the significance of back quotes in a command line?

### Analytical Type

- 1. Write while and Until statement.
- 2. Write If statement.
- 3. Give various looping control structure.
- 4. Write the syntax of IF in Bourne Shell with example.
- 5. Write the syntax of case control structure with example.

## UNIT-5

## UNIX SYSTEM COMMUNICATION

### SYLLABUS

Unix System Communication: Introduction, write, read, wall commands, sending and handling mails. System Administration: Roles of a System Administrator, File System Maintenance, System Startup and Shutdown, User Management, Backup and Restore, Daemons, Domain Name System DNS, Distributed File System.

## UNIX SYSTEM COMMUNICATION

### INTRODUCTION

As man started communicating through computers Unix OS running on the computers led the way, armed with ingenious software that took advantage of the almost total hardware independence achieved by it. A direct application of a network system, communication is handled expertly by Unix. Let us examine one by one what tools it offers.

### THE WRITE COMMAND

The write command can be used by any user to write something on someone else's terminal, provided the recipient of the message permits communication.

```
$ write sudha
Hey How r u?
Just wanted to say Hello
Ctrl d
```

On executing this command the message would be relayed to the user whose login name is sudha. She would hear a beep on his terminal, followed by the message:

```
Message from latha on tty3a[Tue nov 24 15:13:54]...
Hey How r u?
Just wanted to say Hello
EOF
```

There are two prerequisites for a smooth write operation:

- a) The recipient must be logged in, else an error message is inevitable
- b) The recipient must have given permission for messages to reach his or her terminal. This is done by saying at the $ prompt

```
$ mesg -y
You can deny write permission to your terminal by saying
$ mesg -n
```

A superuser however can write to any terminal, irrespective of whether mesg has been set to -y or -n

There are two ways ascertain who all are logged in and who allow messages to be written to their terminals and then run the write command.

- 1. finger is one command that displays a list of all those who have logged in and places a * next to those terminals where mesg is set to -n.

```
$finger -i
```

| Login | TTY | when | idle |
|---|---|---|---|
| Uma | *tty01 | Fri nov 13 13:23 | 9 minutes 12 seconds |
| Pami | tty3f | Fri nov 13 13:21 | 23 seconds |
| Suji | tty3a | Fri nov 13 12:59 | |
| Raju | *tty3c | Fri nov 13 12:45 | |
| Ramu | *tty3e | Fri nov 13 11:01 | |

- 2. The Who command lists all the users who are currently logged in. when used with the -T option, it places a '+' next to the users who have allowed messages and 'a-' sign beside others

```
$ who -T
```

| Login | TTY | when | idle |
|---|---|---|---|
| Uma | -tty01 | Fri nov 13 13:23 | 9 minutes 12 seconds |
| Pami | +tty3f | Fri nov 13 13:21 | 23 second |
| Suji | +tty3a | Fri nov 13 12:59 | |
| Raju | -tty3c | Fri nov 13 12:45 | |
| Ramu | -tty3e | Fri nov 13 11:01 | |

Now try to write to somebody who has set mesg to n on his terminal

```
$write Suji
```

Permission denied.

```
$
```

If a user has logged in at more than one terminals( tty3a, tty3b, tty3c) a message only to one terminal

```
$write Raju tty3c
```

Have u finished lunch

Ctrl d

If you want to send a message to all terminals with login name Raju

```
$ write Raju
```

Have u practiced all unix commands
