# 7. Given the following definitions

```
char *message = "Programming in Objective-C is fun";
char *message2 = "You said it";
NSString *str1 = @"x @1";
int x = 100
```

determine whether each NSLog call from the following sets is valid and produces the same output as other calls from the set.

```
/* set 1 */
NSLog (@"Programming in Objective-C is fun");
NSLog (@"%s", "Programming in Objective-C is fun");
NSLog (@"%s", message);
```

```
/* set 2 */
NSLog (@"You said it");
NSLog (@"%s", message2);
NSLog (@"%s", message2[0]);
```

```
/* set 3 */
NSLog (@"it");
NSLog (@"%s", message2 + 4);
NSLog (@"%s", message2[4]);
```

8. Write a program that prints all its command-line arguments, one per line at the terminal. Notice the effect of enclosing arguments that contain space characters inside quotation marks.

# 9. Which of the following statements produce the output This is a test? Explain.

```
NSLog (@"This is a test");
NSLog ("This is a test");
NSLog (@"%s", "This is a test");
NSLog (@"%s", @"This is a test");
NSLog (@"%s", @"This is a test");
NSLog (@"%s", @"This is a test");
NSLog (@"%s", @"This is a test");
NSLog (@"%s", @"This is a test");
```