```
while ( *tt++ = *ss++ ) ;
printf ( "\n%s", t );
}
```

# Output

Lumps, bumps, swollen veins, new pains

# Explanation

The program begins by assigning the base addresses of strings s [ ] and t [ ] to the character pointers ss and tt. The while loop that follows next may raise a few eyebrows. We have made it compact by combining the assignment, test condition and the incrementation in the while loop itself. In effect, the while has been reduced to:

```
while ( *tt++ = *ss++ ) ;
```

Here the null statement is executed so long as the condition remains true. How the condition is evaluated is like this...

In the while the value at the address stored in ss replaces the value at the address stored in tt. After assignment the test is carried out to decide whether the while loop should continue or not. This is done by testing the expression **tt for truth/falsity. Since currently tt is pointing to 'l' of 'lumps', **tt gives 'l' which is a truth-value. Following this ss and tt both are incremented, so that they have the addresses of the first elements of strings s [ ] and t [ ] respectively. Since the condition has been satisfied the null statement is executed. This goes on till the end of the string s [ ] is encountered, which is marked by the presence of a '\0', having ASCII value 0. When this character is stored in tt, **tt would give '\0'. This time when the condition is tested, it evaluates to

false since **tt yields a 0 (ASCII value of '\0'). Thus, all elements of the first string are faithfully copied into the second one, including the '\0'. On printing out string t [ ], we get the entire string as it was in s [ ].

```
(20) main()
{
 int arr[12];
 printf ( "\n%d", sizeof ( arr ) );
 }
```

# Output

24

# Explanation

The sizeof( ) operator gives the size of its argument. As arr [ ] is an integer array of 12 elements, saying sizeof ( arr ) gives us the size of this array. Each integer is 2 bytes long, hence the array arr [ ] engages twice the number of elements, i.e. 24 bytes.

```
(21) main()
{
 char *mess[ ] = {
 "Some love one",
 "Some love two",
 "I love one",
 "That is you"
 };
 printf ( "\n%d %d", sizeof ( mess ), sizeof ( mess [ 1 ] ) );
 }
```

# Output