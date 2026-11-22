```
area = LENGTH * WIDTH;
NSLog(@"The value of area : %d", area);
NSLog(@"%c", NEWLINE);
return 0;
}
```

# const Keyword

Constants of a specific type can be declared with the const prefix, as seen below.

```
const typevariable = value;
```

# Example:

```
#import <Foundation/Foundation.h>
int main() {
   const int LENGTH = 20;
   const int WIDTH = 15;
   const char NEWLINE = '\n';
   int area;
   area = LENGTH * WIDTH;
   NSLog(@"The value of area : %d", area);
   NSLog(@"%c", NEWLINE);
   return 0;
}
```

# OPERATORS IN OBJECTIVE-C

An operator in Objective-C is a symbol that instructs the compiler to do particular mathematical or logical operations. The Objective-C language has several built-in operators, including the following:

+   - Arithmetic Operators
+   - Assignment Operators
+   - Relational Operators
+   - Bitwise Operators
+   - Logical Operators
+   - Misc Operators