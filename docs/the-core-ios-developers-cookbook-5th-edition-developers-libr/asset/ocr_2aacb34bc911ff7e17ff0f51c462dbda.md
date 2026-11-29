# Objective-C Literals

Think about how often you type cookie-cutter templates like [NSNumber numberWithInteger:5] to produce number objects in your code. Perhaps you've defined macros to simplify your coding. Beginning in Xcode 4.4 and LLVM 4.0, Objective-C literals introduce features that transform awkward constructs such as NSNumber and NSArray creation instances into easy-to-read parsimonious expressions.

Speaking as those who long created/used macro definitions for the NSNumber declarations, we love the way these literals provide more readable, succinct code. These literals save an enormous amount of typing and provide a natural, coherent presentation.

Now, instead of establishing an endless series of those declarations, you can use a simple literal like @5. This number literal is just like the string literals you've used for years. With strings, follow the at sign with a string constant (for example, @"hello"); with numbers, use an at sign followed by a number value. Similar literals simplify the creation and indexing of NSDictionarys and NSArrays.

This new advance squeezes together previously wordy constructs to create simpler, more succinct representations.

# Numbers

Through the magic of its LLVM Clang compiler, Xcode's number literals allow you to wrap scalar values like integers and floating-point numbers into object containers. Just add an @ prefix to a scalar. For example, you can transform 2.7182818 to a conforming NSNumber object as follows:

```
NSNumber *eDouble = @2.7182818;
```

This number literal is functionally equivalent to the following:

```
NSNumber *eDouble = [NSNumber numberWithDouble: 2.7182818];
```