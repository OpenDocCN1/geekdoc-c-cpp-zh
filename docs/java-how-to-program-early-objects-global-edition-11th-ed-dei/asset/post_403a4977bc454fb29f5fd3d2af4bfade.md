
## 25.6

```
jshell> System.out.println("A")
A
jshell>     System.out.println("A") // indented 3 spaces
A
jshell>          System.out.println("A") // indented 6 spaces
A
jshell>
```

## 25.7

a) valid. b) invalid (space not allowed). c) valid. d) invalid (can't begin with a digit).

```
jshell> int first
first => 0
jshell> int first number
Error:
| '; expected
| int first number
| ^
jshell> int first1
first1 => 0
jshell> int ifirst
Error:
| '.class' expected
| int ifirst
| ^
Error:
not a statement
int ifirst
^
Error:
'; expected
unexpected type
required: value
found:    class
int ifirst
^--^
Error:
missing return statement
int ifirst
| ^
=>------^
jshell>
```

## 25.8

```
jshell> "Unmatched brace { in a string is OK"
$1 ==> "Unmatched brace { in a string is OK"
jshell>
```

## 25.9

```
jshell> System.out.println("seems OK")
seems OK

jshell> System.out.println("missing something?")
Error:
unclosed string literal
System.out.println("missing something?")
^

jshell> System.out.println("missing something else?")
Error:
';' expected
System.out.println("missing something else?")
^
Error:
cannot find symbol
  symbol:   variable println
System.out.println("missing something else?")
^------------------^

jshell>
```

## 25.10

```
jshell> System.out.print("Happy ")
Happy
jshell> System.out.print("Birthday")
Birthday
jshell> /save mysession

jshell> /open mysession
Happy Birthday
jshell>
```

## 25.11

```
jshell> System.out.println("Happy ")
Happy
jshell> System.out.println("Birthday")
Birthday
jshell> /save mysession

jshell> /open mysession
Happy
Birthday
jshell>
```

## 25.12

```
jshell> int x = 10
x ==> 10

jshell> int y = 20
y ==> 20
```

## 25.13

```
jshell> x + y
$3 ==> 30

jshell> /reset
| Resetting state.

jshell> /list

jshell>
```

## 25.14

```
jshell> System.out.println("Welcome\nto\nJShell!")
Welcome
to
JShell!
jshell>
```

## 25.15

```
jshell> System.out.println("before\tafter\nbefore\tafter")
before after after
before after
jshell>
```

## 25.16

Two.

```
jshell> System.out.println("Bad escap\e")
| Error:
| illegal escape character
| System.out.println("Bad escap\e")
| ^
jshell>
```

## 25.17

```
jshell> System.out.println("Displaying backslashes \\")
Displaying backslashes \\
jshell>
```

## 25.18

```
jshell> System.out.println("\"This is a string in quotes\"")
"This is a string in quotes"
jshell>
```

## 25.19

```
jshell> System.out.println("Happy Birthday!\rSunny")
Sunny Birthday!
jshell>
```

## 25.19 a)

```
jshell> System.out.printf("%s%n%s%n", "Welcome to ", "Java
   Programming!")
|  Error:
|  ';' expected
|  System.out.printf("%s%n%s%n", "Welcome to ", "Java Programming!"
|                                                                  ^
|  Error:
|  cannot find symbol
|  symbol:   variable printf
|  System.out.printf("%s%n%s%n", "Welcome to ", "Java Programming!"
|  ^---------------------------------------------------------------^
jshell>
```

## 25.19 b)

```
jshell> System.out.printf("%s%n%s%n" "Welcome to " "Java Programming!")
|  Error:
|  ')' expected
|  System.out.printf("%s%n%s%n" "Welcome to " "Java Programming!")
|                                                                  ^
jshell>
```

## 25.19 c)

```
jshell> System.out.printf("%s%n", "Welcome to ", "Java
Programming!")
Welcome to
36 ==> java.io.PrintStream@6bd41c02
jshell>
```

## 25.19 d)

```
jshell> System.out.printf("%s%n%s%n", "Welcome to ")
Welcome to
| java.util.MissingFormatArgumentException thrown: Format
specifier '%s'
| at Formatter.format (Formatter.java:2524)
| at PrintStream.format (PrintStream.java:974)
| at PrintStream.printf (PrintStream.java:870)
| (#7:1)
jshell>
```

## 25.19 e)

```
jshell> System.out.printf("%d%s%n%s%n", "Welcome to ", "Java
Programming!")
| java.util.IllegalFormatConversionException thrown: d !=
| java.lang.String
| at Formatter$FormatSpecifier.failConversion
| (Formatter.java:4275)
| at Formatter$FormatSpecifier.printInteger
| (Formatter.java:2790)
| at Formatter$FormatSpecifier.print (Formatter.java:2744)
| (continued...)
at Formatter.format (Formatter.java:2525)
at PrintStream.format (PrintStream.java:974)
at PrintStream.printf (PrintStream.java:870)
at (#8:1)
jshell>
```

```
jshell> System.out.printf("%s%n%s%n", 23, "Java Programming!")
23
Java Programming!
$9 ==> java.io.PrintStream@6d4b1c02
jshell>
```

## 25.20

```
jshell> /imports
import java.io.*
import java.math.*
import java.net.*
import java.nio.file.*
import java.util.*
import java.util.concurrent.*
import java.util.function.*
import java.util.prefs.*
import java.util.regex.*
import java.util.stream.*
jshell>
```

## 25.21

```
jshell> import java.util.Scanner
jshell> Scanner input = new Scanner(System.in)
input ==> java.util.Scanner[delimiters=\p{javaWhitespace}+] ...
\E[Infinity string=\Q\E]
jshell> int number = input.nextInt()
hello
java.util.InputMismatchException thrown:
at Scanner.throwFor (Scanner.java:860)
at Scanner.next (Scanner.java:1497)
at Scanner.nextInt (Scanner.java:2161)
at Scanner.nextInt (Scanner.java:2115)
at (#2:1)
jshell>
```

## 25.22

```
jshell> Scanner input = new Scanner(System.in)
input ==> java.util.Scanner[delimiters=\p{javaWhitespace}+] ...
\E[Infinity string=\Q\E]
jshell> int number = input.nextInt()
hello
|  java.util.InputMismatchException thrown:
|  at Scanner.throwFor (Scanner.java:860)
|  at Scanner.next (Scanner.java:1497)
|  at Scanner.nextInt (Scanner.java:2161)
|  at Scanner.nextInt (Scanner.java:2115)
|  at (#2:1)
|
jshell>
```

## 25.23 JShell appears to hang while it waits for the user to type a value and press Enter.

```
jshell> Scanner input = new Scanner(System.in)
input ==> java.util.Scanner[delimiters=\p{javaWhitespace}+] ...
\E[infinity string]/?Q?E]
jshell> int value = input.nextInt()
```

## 25.24

```
jshell> class Demonstration {
...> import java.util.Scanner;
...> }
|  Error:
|  illegal start of type
|  import java.util.Scanner;
|  ^
|  Error:
|  <identifier> expected
|  import java.util.Scanner;
|  ^
jshell> import java.util.Scanner
jshell> class Demonstration {
...> }
|  created class Demonstration
jshell>
```

## 25.25

```
jshell> /reset
|  Resetting state.
jshell> String id = "Natasha"
id ==> "Natasha"
jshell> int ID = 413
ID ==> 413
jshell> /list
1 : String id = "Natasha";
2 : int ID = 413;
jshell>
```

## 25.26

```
jshell> String month = "April"
month ==> "April"

jshell> System.out.println(month)
April

jshell> int age = 65
age ==> 65

jshell> System.out.println(age)
65

jshell>
```

## 25.27

```
jshell> 2147483647 + 1
$9 ==> 2147483648

jshell> -2147483648 - 1
$10 ==> 2147483647

jshell>
```

## 25.28

```
jshell> 1234567890 == 1_234_567_890
$4 ==> true

jshell> System.out.println(1234567890)
1234567890

jshell> System.out.println(1_234_567_890)
1234567890

jshell> 1234567890 / 2
$5 ==> 617283945

jshell> 1_234_567_890 / 2
$6 ==> 617283945

jshell>
```

## 25.29

```
jshell> (17+23) == (17 + 23)
$7 ==> true

jshell>
```

## 25.30

```
jshell> int number1 = 10
number1 ==> 10

jshell> int number2 = 20
number2 ==> 20

jshell> System.out.printf("Sum is %d%n", (number1 + number2))
Sum is 30
$10 ==> java.io.PrintStream@1794d431

jshell> System.out.printf("Sum is %d%n", number1 + number2)
Sum is 30
$11 ==> java.io.PrintStream@1794d431

jshell>
```

## 25.31

```
jshell> int x = 14
x ==> 14

jshell> x = 27
x ==> 27

jshell>
```

## 25.32

```
jshell> int y = 29
y ==> 29

jshell> System.out.println(y)
29

jshell> y
y ==> 29
```

## 25.33

```
jshell> int b = 7
b ==> 7

jshell> int m = 9
m ==> 9

jshell> bm
|  Error:
|  cannot find symbol
|  symbol:   variable bm
|  bm
|  ^^

jshell> b * m
$3 ==> 63

jshell>
```

## 25.34 a) 2. b) 1.

```
jshell> 8 / 4
$4 ==> 2

jshell> 7 / 5
$5 ==> 1

jshell>
```

## 25.35

```
jshell> 0 / 1
$6 ==> 0

jshell> 1 / 0
| java.lang.ArithmeticException thrown: / by zero
| at (#7:1)

jshell> 0 / 0
| java.lang.ArithmeticException thrown: / by zero
| at (#8:1)

jshell>
```

## 25.36

```
jshell> (3 + 4 + 5) / 5
$9 ==> 2

jshell> 3 + 4 + 5 / 5
$10 ==> 8

jshell>
```

## 25.37

```
jshell> 5 / 2 * 2 + 4 % 3 + 9 - 3
$11 ==> 11

jshell>
```

## 25.38

```
jshell> 7 == 7
$12 ==> true

jshell> 7 != 7
$13 ==> false

jshell> 7 < 7
$14 ==> false

jshell> 7 <= 7
$15 ==> true

jshell> 7 > 7
$16 ==> false
```
