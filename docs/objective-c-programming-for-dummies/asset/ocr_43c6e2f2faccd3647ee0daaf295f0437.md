You find a number of different kinds of statements. In this chapter, I show you two of them:

+   ✓ Declarations of a variable allow space for data. They look something like this:

```
int aNumber;
```

Declarations are used to allocate areas in memory where you can store data.

+   ✓ Instructions, or “do this, please.” They usually look like the following:

```
a = b + c;
NSLog(@"Yo Stella");
```

Instructions can consist of the following:

Operators, which are symbols that represent operations. For example the +, shown in the preceding example, is an arithmetic operator. I cover operators in this chapter.

Functions, which are groups of statements. NSLog, printf, and main are examples of a function. I cover functions in Chapter 5.

Objects, which group together methods (similar to a function) and data. I cover objects in Chapters 6 and 7.

You also find other kinds of statements. One kind you’ll be using describes how data is structured (see Chapter 5 for more on data structures). Another kind of statement has to do with the language itself, such as typedef, which I cover in Chapter 5. You also find control statements, such as the if statement, which I start explaining later in this chapter in the section “Making Logical Decisions in Your Code.” I finish that explanation, along with loops, in Chapter 9.

Your program will also have other lines of code. These lines will consist of things like compiler directives such as

```
@implementation
```

as well as preprocessor directives (the preprocessor is used by the compiler before compilation to expand macros, which are brief abbreviations for longer constructs) such as

```
#include
```

I explain compiler and preprocessor directives as you need to use them.

Computer languages are really like all other languages in that they have syntax and semantics. Because the compiler will be happy to give you syntax errors, and some things you will read will use the term semantics, I explain what each means.