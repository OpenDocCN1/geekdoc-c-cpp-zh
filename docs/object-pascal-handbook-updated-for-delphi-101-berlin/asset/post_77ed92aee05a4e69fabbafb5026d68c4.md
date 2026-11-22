
current statement. A compound statement inside another compound statement is indented four spaces, and so on:

```
if ... then
    statement;
if ... then
begin
    statement1;
    statement2;
end;
if ... then
begin
    if ... then
        statement1;
    statement2;
end;
```

Again, programmers have different interpretations of this general rule. Some programmers indent the begin and end statements to the level of the inner code, other programmers put the begin at the end of the line of previous statement (in a C-like fashion). This is mostly a matter of personal taste.

A similar indentation format is often used for lists of variables or data types:

```
type
    Letters = ('A', 'B', 'C');
    AnotherType = ...;
var
    Name: string;
    I: Integer;
```

In the past it was also common to use a column-based indentation of the separator, when declaring custom types and variables, but this is now less frequent. In such a case, the code above will look like the not-recommended code below:

```
type
    Letters = ('A', 'B', 'C');
    AnotherType = ...;
var
    Name : string;
    I    : Integer;
```

Indentation is also used commonly for statements that continue from the previous line or for the parameters of a function (if you don't put each parameter on a separate line):

```
MessageDlg('This is a message',
    mtInformation, [mbOk], 0);
```

## Syntax Highlighting

To make it easier to read and write Object Pascal code, the IDE editor has a feature called syntax highlighting. Depending on the meaning in the language of the words you type, they are displayed using different colors and font styles. By default, keywords are in bold, strings and comments are in color (and often in italic), and so on.

Reserved words, comments, and strings are probably the three elements that benefit most from this feature. You can see at a glance a misspelt keyword, a string not properly terminated, and the length of a multiple-line comment.

You can easily customize the syntax highlight settings using the Editor Colors page of the Options dialog box of the IDE. If you are the only person using your computer to look to Object Pascal source code, choose the colors you like. If you work closely with other programmers, you should all agree on a standard color scheme. I often found that working on a computer with a different syntax coloring than the one I normally use was really confusing.

### Error Insight and Code Insights

The IDE editor has many more features to help you write correct code. The most obvious is Error Insight, that places a red squiggle under source code elements it doesn’t understand, in the same fashion that a word processor marks spelling mistakes.

**note** At times you need to compile your program a first time to avoid having Error Insight indications for perfectly legitimate code. Also saving a file such as a form might force the inclusion of the proper units required for the current components, solving incorrect Error Insight indications.

Other features, like Code Completion, help you write code by providing a list of legitimate symbols in the place where you are writing. When a function or method has parameters, you’ll see those listed as you type. And you can also hover over a symbol to see its definition. However, these are editor specific features that I don’t want to delve into in detail, as I want to remain focused on the language and not discuss the IDE editor in detail (even if it is by far the most common tools used for writing Object Pascal code).

## Language Keywords

Keywords are all the identifiers reserved by the language. These are symbols that have a predefined meaning and role and you cannot use them in a different context. Formally there is a distinction between reserved words and directives: Reserved words cannot be used as identifiers, while directives have a special meaning but could be used also in a different context (although you are recommended not to do so). In practice, you should not use any keyword as an identifier.

If you write some code like the following (where `property` is indeed a keyword):

```
var
property: string
```

you'll see an error message like:

```
E2029 Identifier expected but 'PROPERTY' found
```

In general when you misuse a keyword, you'll get different error messages depending on the situation, as the compiler recognizes the keyword, but gets confused by its position in the code or by the following elements.

Here I don't want to show a complete list of keywords, as some of them are rather obscure and rarely used, but only list a few, grouping them by their role. It will take me several chapters to explore all of these keywords and others I'm skipping in this list.

> Notice that some keywords can be used in different contexts, and here I'm generally referring only to the most common context (although a couple of keywords are listed twice). One of the reasons is that over the years the compiler team wanted to avoid introducing new keywords, as this might break existing applications, so they recycled some of the existing ones.

So let's start our exploration of keywords with some you've already seen in the initial demo source code and that are used to define the **structure of an application project**:

| program | Indicates the name of an application project |
| library | Indicates the name of a library project |
| package | Indicates the name of a package library project |
| unit | Indicates the name of a unit, a source code file |
| uses | Refers to other units the code relies upon |
| interface | The part of a unit with declarations |
| implementation | The part of a unit with the actual code |
| initialization | Code executed when a program starts |
| finalization | Code executed on program termination |
| begin | The start of a block of code |
| end | The end of a block of code |

Another set of keywords relates to the declaration of different basic **data types** and variables of such data types:

| type | Introduces a block of type declarations |
| var | Introduces a block of variable declarations |
| const | Introduces a block of constant declarations |
| set | Defines a power set type |
| string | Defines a string variable or custom string type |
| array | Defines an array type |
| record | Defines a record type |
| integer | Defines an integer variable |
| real, single, double | Define floating point variables |
| file | Defines a file |

> **note** There are many other data types defined in Object Pascal that I will cover later.

A third group includes keywords are used for the **basic language statements**, such as conditions and loops, including also functions and procedures:

| if | Introduces a conditional statement |
| then | Separates the condition from the code to execute |
| else | Indicates possible alternative code |
| case | Introduces a conditional statement with multiple options |
| of | Separates the condition from the options |
| for | Introduces a fixed repetitive cycle |
| to | Indicates the final upper value of the for cycle |
| downto | Indicates the final lower value of the for cycle |
| in | Indicates the collection to iterate over in a cycle |
| while | Introduces a conditional repetitive cycle |
| do | Separates the cycle condition from the code |
| repeat | Introduces a repetitive cycle with a final condition |
| until | Indicates the final condition of the cycle |
| with | Indicates a data structure to work with |
| function | A sub-routine or group of statements returning a result |
| procedure | A sub-routine or group of statements which doesn't return a result |
| inline | Requests the compiler to optimize a function or procedure |
| overload | Allows the reuse of the name of a function or procedure |

### Many other keywords relate with classes and objects:

| class | Indicates a class type |
| object | Used to indicate an older class type (now deprecated) |
| abstract | A class that is not fully defined |
| sealed | A class from which other classes cannot inherit |
| interface | Indicates an interface type (listed also in the first group) |
| constructor | An object or class initialization method |
| destructor | An object or class cleanup method |
| virtual | A virtual method |
| override | The modified version of a virtual method |
| inherited | Refers to a method of the base class |
| private | Portion of a class not accessible from the outside |
