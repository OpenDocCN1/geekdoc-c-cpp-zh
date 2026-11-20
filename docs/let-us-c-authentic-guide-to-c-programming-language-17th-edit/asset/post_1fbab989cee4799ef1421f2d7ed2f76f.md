
```c
while ( ( ch = getc ( fp ) ) != EOF )
putch ( ch ) ;
```

## Bug 16

Confusing the operator -> with the operator . while referring to a structure element. On the left of . operator a structure variable should occur, whereas on the left of -> operator a pointer to a structure should occur. Following example demonstrates this:

```c
struct emp { char name[ 35 ] ; int age ; } ;
struct emp e = { "Dubhashi", 40 } ;
struct emp *p ;
printf ( "\n%s%d", e.age ) ;
p = &e ;
printf ( "\n%d%d", p->age ) ;
```

## Bug 17

Exceeding the range of integers and chars. Consider the following code snippet:

```c
char ch ;
for ( ch = 0 ; ch <= 255 ; ch++ )
printf ( "\n%c%d", ch, ch )
```

This is an indefinite loop. Reason is, ch has been declared as a char and its valid range is -128 to +127. So when ch tries to become 128 (through ch++), the range is exceeded. As a result, the -128, gets assigned to ch. So the condition is satisfied and the control remains within the loop.

## ASCII Chart

![](img/b89c7894022dcee44acd869c71d258b6_459_0.png)

> "The bread and butter for any programmer..."

When it is time to represent an A in memory, whether I press it or you press it from keyboard, the same binary should get used. This calls for a standard way of representing it. This chapter shows which is that standard...

There are 256 distinct characters used by PCs and Laptops. They can be grouped as shown in Figure D.1.

| Character Type | No. of Characters |
| :--- | :--- |
| Capital letters | 26 |
| Small-case Letters | 26 |
| Digits | 10 |
| Special Symbols | 32 |
| Control Character | 34 |
| Graphics Character | 128 |
| | Total = 256 |

## Figure D.1

This 256 character set is listed in the following pages. Out of the 128 graphic characters the ones that can be used for drawing single line and double line boxes are shown in Figure D.2.

![](img/b89c7894022dcee44acd869c71d258b6_460_0.png)

## Figure D.2

| Value | Char | Value | Char | Value | Char | Value | Char | Value | Char | Value | Char |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | ⌂ | 22 | ¶ | 44 | , | 66 | B | 88 | X | 110 | n |
| 1 | ☺ | 23 | § | 45 | - | 67 | C | 89 | Y | 111 | o |
| 2 | ☻ | 24 | ↕ | 46 | . | 68 | D | 90 | Z | 112 | p |
| 3 | ♥ | 25 | ↓ | 47 | / | 69 | E | 91 | [ | 113 | q |
| 4 | ♦ | 26 | → | 48 | 0 | 70 | F | 92 | \\ | 114 | r |
| 5 | ♣ | 27 | ← | 49 | 1 | 71 | G | 93 | ] | 115 | s |
| 6 | ♠ | 28 | ↑ | 50 | 2 | 72 | H | 94 | ^ | 116 | t |
| 7 | • | 29 | ↓ | 51 | 3 | 73 | I | 95 | _ | 117 | u |
| 8 | ░ | 30 | ▲ | 52 | 4 | 74 | J | 96 | ` | 118 | v |
| 9 | ▒ | 31 | ▼ | 53 | 5 | 75 | K | 97 | a | 119 | w |
| 10 | ▓ | 32 | ! | 54 | 6 | 76 | L | 98 | b | 120 | x |
| 11 | ♂ | 33 | " | 55 | 7 | 77 | M | 99 | c | 121 | y |
| 12 | ♀ | 34 | # | 56 | 8 | 78 | N | 100 | d | 122 | z |
| 13 | ♪ | 35 | $ | 57 | 9 | 79 | O | 101 | e | 123 | { |
| 14 | ♫ | 36 | % | 58 | : | 80 | P | 102 | f | 124 | | |
| 15 | ☼ | 37 | & | 59 | ; | 81 | Q | 103 | g | 125 | } |
| 16 | ► | 38 | ' | 60 | < | 82 | R | 104 | h | 126 | ~ |
| 17 | ◄ | 39 | ( | 61 | = | 83 | S | 105 | i | 127 | ⌂ |
| 18 | ↕ | 40 | ) | 62 | > | 84 | T | 106 | j | 128 | Ç |
| 19 | ‼ | 41 | * | 63 | ? | 85 | U | 107 | k | 129 | ü |
| 20 | ¶ | 42 | + | 64 | @ | 86 | V | 108 | l | 130 | é |
| 21 | § | 43 | , | 65 | A | 87 | W | 109 | m | 131 | â |
| 132 | à | 154 | Ü | 176 | ° | 198 | ¶ | 220 | ■ | 242 | ≥ |
| 133 | â | 155 | ¢ | 177 | ÷ | 199 | ¦ | 221 | □ | 243 | ≤ |
| 134 | ä | 156 | £ | 178 | ¤ | 200 | ¸ | 222 | ■ | 244 | ¡ |
| 135 | ç | 157 | ¥ | 179 | ¿ | 201 | ¡ | 223 | ■ | 245 | ¬ |
| 136 | ê | 158 | ₧ | 180 | ´ | 202 | º | 224 | α | 246 | ÷ |
| 137 | ë | 159 | ƒ | 181 | ± | 203 | ³ | 225 | β | 247 | ≈ |
| 138 | ì | 160 | á | 182 | ¾ | 204 | ¶ | 226 | Γ | 248 | ° |
| 139 | î | 161 | í | 183 | ¶ | 205 | § | 227 | π | 249 | • |
| 140 | ï | 162 | ó | 184 | ¶ | 206 | ¶ | 228 | Σ | 250 | · |
| 141 | ñ | 163 | ú | 185 | § | 207 | ÷ | 229 | σ | 251 | √ |
| 142 | ò | 164 | ñ | 186 | ¶ | 208 | ▓ | 230 | µ | 252 | n |
| 143 | ô | 165 | Ñ | 187 | ¶ | 209 | ¶ | 231 | τ | 253 | ² |
| 144 | õ | 166 | ª | 188 | ¶ | 210 | ¶ | 232 | Φ | 254 | ■ |
| 145 | ö | 167 | º | 189 | ¶ | 211 | ¶ | 233 | θ | 255 | ■ |
| 146 | ÷ | 168 | ¿ | 190 | ¶ | 212 | ¶ | 234 | Ω | | |
| 147 | ø | 169 | ¬ | 191 | ¶ | 213 | ¶ | 235 | δ | | |
| 148 | ù | 170 | ¬ | 192 | ¶ | 214 | ¶ | 236 | ∞ | | |
| 149 | ú | 171 | ½ | 193 | ¶ | 215 | ¶ | 237 | ø | | |
| 150 | Û | 172 | ¼ | 194 | ¶ | 216 | ¶ | 238 | ε | | |
| 151 | Ù | 173 | ¡ | 195 | ¶ | 217 | ¶ | 239 | ∩ | | |
| 152 | Ý | 174 | « | 196 | ¶ | 218 | ¶ | 240 | ≡ | | |
| 153 | ¥ | 175 | » | 197 | ¶ | 219 | ■ | 241 | ± | | |

## Periodic Tests

![](img/b89c7894022dcee44acd869c71d258b6_463_0.png)

> "When confident, get tested..."

You should never take a test, when you are not prepared. You should never give up an opportunity to get tested, when you are fully prepared and confident. This chapter will help you check your strengths and weaknesses, once you are prepared and confident...

## Periodic Test I

### (Based on Chapters 1 to 7)

Time : 90 Minutes
Maximum Marks : 40

### [A] Fill in the blanks:

- (1) The expression i++ is same as ______.
- (2) ______ type of values cannot be checked using switch-case.
- (3) Every instruction in a C program must end with a ______.
- (4) The size of an int data type is ______ bytes.
- (5) Statements written in ______ loop get executed for once even if the condition is false.

### [B] State True or False:

- (1) The statement for ( ; ; ) is a valid statement.
- (2) The else clause in an if - else if - else statement goes to work if all the ifs fail.
- (3) The ^ operator is used for performing exponentiation operations in C.
- (4) C allows only one variable on the left hand side of = operator.
- (5) Conditional operators cannot be nested.

### [C] What would be the output of the following programs:

[5 Marks, 1 Mark each]

```c
(a) # include <stdio.h>
int main( )
{
    int x = 5, y, z;
    y = x++ ;
    z = x-- ;
    printf( " %d %d %d", x, y, z ) ;
    return 0 ;
}
```

```c
(b) # include <stdio.h>
int main( )
{
int i = 65 ;
char ch = i ;
printf ( "%d %c", ch, i ) ;
return 0 ;
}
```

```c
(c) #include <stdio.h>
int main()
{
int i, j ;
for ( i = 1 ; i <= 2 ; i++ )
{
for ( j = 1 ; j <= 2 ; j++ )
{
if ( i == j )
break ;
printf ( "%d %d", i, j ) ;
}
}
return 0 ;
}
```

```c
(d) #include <stdio.h>
int main()
{
int x = 3, i = 1 ;
while ( i <= 2 )
{
printf ( "%d ", x *= x + 4 ) ;
i++ ;
}
return 0 ;
}
```

```c
(e) #include <stdio.h>
int main()
{
int a, b = 5 ;
a = !b ;
b = !a ;
printf ( "%d %d", a, b ) ;
return 0 ;
}
```

### [D] Point out the error, if any, in the following programs:
[5 Marks, 1 Mark each]

```c
(a) # include <stdio.h>
int main()
{
int i = 10, j = 20 ;
if ( i = 5) && if ( j = 10 )
printf( "Have a nice day" ) ;
return 0 ;
}
```

```c
(b) # include <stdio.h>
int main()
{
int x = 10 ;
if ( x >= 2 ) then
printf( "\n%d", x ) ;
return 0 ;
}
```

```c
(c) # include <stdio.h>
int main()
{
int x = 0, y = 5, z = 10, a ;
a = x > 1 ? y > 1 : z > 1 ? 100 : 200 : 300 ;
printf( "%d", a ) ;
return 0 ;
}
```

```c
(d) # include <stdio.h>
int main()
{
int x = 0, y = 5, z ;
float a = 1.5, b = 2.2, c ;
z = x || b ;
c = a && b ;
printf( "%d %f", z, c ) ;
return 0 ;
}
```

```c
(e) # include <stdio.h>
int main()
{
int a = 10, b = 5, c ;
c += a *= b ;
printf ( "%d %d %d" , a, b, c );
}
```

### [E] Attempt the following: [20 Marks, 5 Marks each]

- (1) Write a program to calculate the sum of the following series:
  1!/2! + 2!/3! + 3!/4! + 4!/5! + ...... + 9!/10!

- (2) Write a program to enter the numbers till the user wants and at the end it should display the count of positive, negative and zeros entered.

- (3) Write a program to find the range of a set of numbers that are input through the keyboard. Range is the difference between the smallest and biggest number in the list.

- (4) If three integers are entered through the keyboard, write a program to determine whether they form a Pythagorean triplet or not.
