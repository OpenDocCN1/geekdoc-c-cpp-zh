```
#define tokenparser(n) NSLog (@"token" #n " = %d",
token##n)

int main(void) {
    int token24 = 60;

    tokenparser(24);
    return 0;
}
```

# defined() Operator

The preprocessor defined operator is used in the constant expressions to verify if an identifier is defined using #define. The value is true if the provided identifier is defined (non-zero). The value is false if the symbol is not specified (zero). The following is the definition of the defined operator:

```
#import <Foundation/Foundation.h>

#if !defined (MESSAGE)
#define MESSAGE "We wish"
#endif

int main(void) {
    NSLog(@"Here message is: %s\n", MESSAGE);
    return 0;
}
```

# PARAMETERIZED MACROS

Simulating functions using parameterized macros is one of OCP's most powerful features. For example, we may have the following code to square a number:

```
int square(int a) {
    return a * a;
}
```

We may modify the preceding code using a macro as follows:

```
#define square(a) ((a) * (a))
```

Before using them, macros with parameters must be specified with the #define directive. The parameter list enclosed by parentheses must come