immediately after the macro name. Spaces are not permitted between the macro name and the open parenthesis. As an example,

```
#import <Foundation/Foundation.h>

#define MAX(x,y) ( (x) > (y) ? (x) : (y) )

int main(void) {
    NSLog(@"The Max between 30 and 20 is %d\n", MAX(20,
    30));
    return 0;
}
```

# TypeDEF IN OBJECTIVE-C

The Objective-C programming language includes a typedef keyword used to rename a type. Below mentioned is an example of how to define the term BYTE for one-byte numbers:

```
typedef unsigned char BYTE;
```

Following this type definition, the identifier BYTE can use as an abbreviation for the type unsigned char, for instance:

```
BYTE by1, by2;
```

Uppercase letters are used by convention for these definitions to remind the user that the type name is only a symbolic abbreviation. However, lowercase letters can also be used, as seen below.

```
typedef unsigned char byte;
```

We may also use typedef to assign a name to a user-defined data type. For example, we may use typedef with the structure to build a new data type and then use that data type to declare structure variables, as seen below explicitly.

```
#import <Foundation/Foundation.h>

typedef struct Books {
    NSString *title;
    NSString *authors;
```