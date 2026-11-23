

The details of `CString`, `Format`, and `AfxMessageBox` are not important for this discussion. What is important is that the variable name `s` is very short and not mnemonic, but it has a scope of only three lines. Its use is allowed because it is unlikely to be confused with any other variable in any context.

## Naming Conventions

Selecting a name doesn't always require a lot of thought and creativity. In many cases, you'll want to use standard techniques for naming. Following are some of the types of data for which you can make use of standard names.

### Counters

Early in your programming career, you probably saw code that used the variable "i" as a counter. It is customary to use `i` and `j` as counters and inner-loop counters, respectively. Be careful with nested loops, however. It's a common mistake to refer to the "ith" element when you really mean the "jth" element. Some programmers prefer using counters like `outerLoopIndex` and `innerLoopIndex` instead.

### Prefixes

Many programmers begin their variable names with a letter that provides some information about the variable's type or usage. On the other hand, there are as many programmers who frown upon using any kind of prefix because they could make evolving code less maintainable in the future. For example, if a member variable is changed from `static` to non-static, this would mean that you have to rename all the uses of that name. This is often time consuming and so most programmers don't bother to rename the variables. As the code evolves, the declarations of the variables change but the names do not. This results in names giving the illusion of conveying semantics but in fact they convey the wrong semantics.

However, often you don't have a choice and you need to follow the guidelines for your company. The following table shows some potential prefixes.

| PREFIX | EXAMPLE NAME | LITERAL PREFIX MEANING | USAGE |
| :--- | :--- | :--- | :--- |
| m<br>m_<br>__ | mData<br>m_data<br>_data | "member" | Data member within a class. |
| s<br>ms<br>ms_ | sLookupTable<br>msLookupTable<br>ms_lookupTable | "static" | Static variable or data member. |
| k | kMaximumLength | "konstant" (German for "constant") | A constant value. Some programmers use all uppercase names to indicate constants. |
| b | bCompleted | "Boolean" | Designates a Boolean value. |
| n<br>mnNum | nLines<br>mnNumLines | "number" | A data member that is also a counter. Since an "n" looks similar to an "m", some programmers instead use "mnNum" as a prefix, as in mnNumLines. |

## Getters and Setters

If your class contains a data member, such as `mStatus`, it is customary to provide access to the member via a getter called `getStatus()` and a setter called `setStatus()`. The C++ language has no prescribed naming for these methods, but your organization will probably want to adopt this or a similar naming scheme.

## Capitalization

There are many different ways of capitalizing names in your code. As with most elements of coding style, the most important thing is that your group standardizes on an approach and that all members adopt that approach. One way to get messy code is to have some programmers naming classes in all lowercase with underscores representing spaces (`priority_queue`) and others using capitals with each subsequent word capitalized (`PriorityQueue`). Variables and data members almost always start with a lowercase letter and either use underscores (`my_queue`) or capitals (`mQueue`) to indicate word breaks. Functions and methods are traditionally capitalized in C++, but, as you've seen, in this book we have adopted the style of lowercase functions and methods to distinguish them from class names. We have adopted a similar style of capitalizing letters to indicate word boundaries for class and data member names.

## Namespaced Constants

Imagine that you are writing a program with a graphical user interface. The program has several menus, including File, Edit, and Help. To represent the ID of each menu, you may decide to use a constant. A perfectly reasonable name for a constant referring to the Help menu ID is `kHelp`.

The name `kHelp` will work fine until one day you add a Help button to the main window. You also need a constant to refer to the ID of the button, but `kHelp` is already taken.

A recommended solution for this is to put your constants in different namespaces, which are discussed in Chapter 1. You create two namespaces: `Menu` and `Button`. Each namespace has a `kHelp` constant and you use them as `Menu::kHelp` and `Button::kHelp`.

## Hungarian Notation

Hungarian Notation is a variable and data member naming convention that is popular with Microsoft Windows programmers. The basic idea is that instead of using single-letter prefixes such as `m`, you should use more verbose prefixes to indicate additional information. The following line of code displays the use of Hungarian Notation:

```
char* pszName; // psz means "pointer to a null-terminated string"
```

The term *Hungarian Notation* arose from the fact that its inventor, Charles Simonyi, is Hungarian. Some also say that it accurately reflects the fact that programs using Hungarian Notation end up looking as if they were written in a foreign language. For this latter reason, some programmers tend to dislike Hungarian Notation. In this book, we use prefixes, but not Hungarian Notation. We feel that adequately named variables don't need much additional context information besides the prefix. We think that a data member named `mName` says it all.

> Good names convey information about their purpose without making the code unreadable.

## USING LANGUAGE FEATURES WITH STYLE

The C++ language lets you do all sorts of terribly unreadable things. Take a look at this wacky code:

```
i++ + ++i;
```

This is unreadable but more importantly, its behavior is undefined by the C++ standard. The problem is that `i++` uses the value of `i` but has a side effect of incrementing it. The standard does not say when this incrementing should be done, only that the side effect (increment) should be visible after the sequence point ";", but the compiler can do it at any point in time during the execution of that line. It's impossible to know which value of `i` will be used for the `++i` part. Running this code with different compilers and platforms can result in different values. The following is another example of code with undefined behavior which you should avoid.

```
a[i] = i++;
```

With all the power that the C++ language offers, it is important to consider how the language features can be used towards stylistic good instead of evil.

## Use Constants

Bad code is often littered with "magic numbers." In some function, the code might be using 2.71828. Why 2.71828? What does that value mean? People with a mathematical background might find it obvious that this represents an approximation of the transcendental value _e_, but most people don't know this. The language offers constants to give a symbolic name to a value that doesn't change, such as 2.71828.

```
const double kApproximationForE = 2.71828;
```

## Use References Instead of Pointers

Traditionally, C++ programmers learned C first. In C, pointers were the only pass-by-reference mechanism, and they certainly worked just fine for many years. Pointers are still required in some cases, but in many situations you can switch to references. If you learned C first, you probably think that references don't really add any new functionality to the language. You might think that they merely introduce a new syntax for functionality that pointers could already provide.

There are several advantages to using references rather than pointers. First, references are safer than pointers because they don't deal directly with memory addresses and cannot be `nullptr`. Second, references are more stylistically pleasing than pointers because they use the same syntax as stack variables, avoiding symbols such as `*` and `&`. They're also easy to use, so you should have no problem adopting references into your style palette. Unfortunately, some programmers think that if they

