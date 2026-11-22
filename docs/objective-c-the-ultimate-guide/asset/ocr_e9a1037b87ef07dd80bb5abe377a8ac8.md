In the production environment, do not save any sensitive data in the log file.

# BEST PRACTICES WITH OBJECTIVE-C CODING CONVENTION

The majority of these standards are intended to align with Apple's documentation and community-accepted best practices. Some are influenced by personal tastes. This section tries to provide a standard method of doing things so that everyone follows the same procedure. It is suggested to do something we do not particularly enjoy in order to be consistent with everyone else.

This section is primarily intended for iOS development, although it also applies to Mac.

# Operators

```
```objc
NSString *foo = @"bar";
NSInteger answer = 52;
answer += 8;
answer++;
answer = 50 + 2;
```
```

To be consistent with other operators, the ++, --, and so on are placed after the variable rather than before it. Unless there is just one operand, operators should always be separated by spaces.

# Types

According to Apple's best practices and 64-bit safety, NSInteger and NSUInteger should be used instead of int, long, and so on. For the same reasons, CGFloat is recommended over float. This code is future-proofed for 64-bit systems.

Apple types should be preferred over basic ones. When working with time intervals, for example, use NSTimeInterval rather than double, even if they are equivalent. This is considered recommended practice and results in more readable code.

# Methods

```
```objc
- (void)someMethod {
    // Do the stuff
}
```
```