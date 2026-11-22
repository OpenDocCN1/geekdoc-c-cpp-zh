```
```objective-c
NSLog(@"The Time :%s\n", __TIME__ );
NSLog(@"The Line :%d\n", __LINE__ );
NSLog(@"ANSI :%d\n", __STDC__ );
return 0;
}
```
```

# OPERATORS OF PREPROCESSORS

To assist us in constructing macros, the Objective-C preprocessor provides the following operators.

# Macro Continuation (\)

A macro must typically be confined to a single line. Use the macro continuation operator in Objective-C to continue a macro that is too long for a single line. As an example,

```
```objective-c
#define message_for(x, y) \
NSLog(@"#x " and " #y ": We miss you\n")
```
```

# Stringize (#)

The stringize or number-sign operator ("#") transforms a macro argument into a string constant when used within a macro definition. Use this operator in a macro with a predefined argument or parameter list. As an example,

```
```objective-c
#import <Foundation/Foundation.h>
```
```

```
```objective-c
#define message_for(x, y) \
NSLog(@"#x " and " #y ": We miss you\n")
```
```

```
```objective-c
int main(void) {
    message_for(Carole, Debra);
    return 0;
}
```
```

# Token Pasting (##)

The token-pasting operator (##) joins two parameters within a macro declaration. It enables the joining of two different tokens in the macro specification into a single token. As an example,

```
```objective-c
#import <Foundation/Foundation.h>
```
```