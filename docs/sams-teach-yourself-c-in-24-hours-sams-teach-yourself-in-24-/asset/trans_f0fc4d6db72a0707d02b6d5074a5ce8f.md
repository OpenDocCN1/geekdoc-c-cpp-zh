

```cpp
104: pType = new int[newSize];
105: for (int i = 0; i < newSize; i++)
106: pType[i] = 0;
107: }
108:
109: int& Array::operator[] (int offset)
110: {
111: int size = getSize();
112: if (offset > 0 && offset < size)
113: return pType[offset];
114: throw XBoundary();
115: return pType[offset];
116: }
117:
118: const int& Array::operator[] (int offset) const
119: {
120: int size = getSize();
121: if (offset >= 0 && offset < size)
122: return pType[offset];
123: throw XBoundary();
124: return pType[offset];
125: }
126:
127: int main()
128: {
129: try
130: {
131: int choice;
132: std::cout << "Enter the array size: ";
133: std::cin >> choice;
134: Array intArray(choice);
135: for (int j = 0; j < 100; j++)
136: {
137: intArray[j] = j;
138: std::cout << "intArray[" << j << "] OK ..."
139: << "\n";
140: }
141: }
142: catch (XBoundary)
143: {
144: std::cout << "Unable to process your input\n";
145: }
146: catch (XSize exception)
147: {
148: exception.printError();
149: }
150: catch (...)
151: {
152: std::cout << "Something went wrong."
153: << " but I've no idea what!" << "\n";
154: }
155: std::cout << "Done\n";
156: return 0;
157: }
```

The output reflects running the program three times, first passing in an array size of 5, then 50,000, and finally 12:

```
Enter the array size: 5
Too small! Received: 5
Done

Enter the array size: 50000
Too big! Received: 50000
Done

Enter the array size: 12
intArray[0] OK ...
intArray[1] OK ...
intArray[2] OK ...
intArray[3] OK ...
intArray[4] OK ...
intArray[5] OK ...
intArray[6] OK ...
intArray[7] OK ...
intArray[8] OK ...
intArray[9] OK ...
intArray[10] OK ...
intArray[11] OK ...
Unable to process your input
Done
```

Listing 24.2 declares a virtual function in the XSize class, printError(), that displays an error message and the actual size of the class. This is overridden in each of the derived classes.

On line 147, the exception object is declared to be a reference. When printError() is called with a reference to an object, polymorphism causes the correct version of printError() to be invoked. The first time through the user asks for an array of size 5. This causes the XTooSmall exception to be thrown; that is the XSize exception caught on line 147. The second time through the user asks for an array of 50,000 and that causes the XTooBig exception to be thrown. This is also caught on line 147, but polymorphism causes the right error string to print. When the user finally asks for an array of size 12, the array is populated until the XBoundary exception is thrown and caught on line 143.

## Writing Professional-Quality Code

With templates and exceptions under your belt, you are well-equipped with some of the more advanced aspects of C++. Before you put the book down, it's worthwhile to take a moment to discuss some points about writing professional-quality code. When you go beyond hobbyist interest and work as part of a development team, you must write code that not only works but can be understood by others. Your code also must be maintained and supported both by you, as the customer's demands change, and also by others after you leave the project.

Although it doesn't matter which style you adopt, it is important to adopt a consistent coding style. A consistent style makes it easier to guess what you mean by a particular part of the code, and you avoid having to look up whether you spelled the function with an initial cap the last time you invoked it.

The following guidelines just one way of doing things, but they've been tested by personal experience. You can just as easily devise up your own, but these will get you started.

Though Ralph Waldo Emerson said, “Foolish consistency is the hobgoblin of small minds,” Emerson never had to deliver a 100,000-line C++ web application program on deadline. Having some consistency in your code is a good thing. It makes your life, and the life of your co-workers, easier if you follow the style of your group. That doesn't mean the style has to be permanently fixed (improvements and new ideas come along all the time), but the consistency makes it easier for everyone to work together.

Understand that there are many different styles, and you can run into serious disagreements on the following topics. Remember that these are guidelines, not absolutes.

### Braces

How to align braces can be the most controversial topic between C and C++ programmers. Here are the tips I suggest:

- Matching braces should be aligned vertically.
- The outermost set of braces in a definition or declaration should be at the left margin. Statements within should be indented. All other sets of braces should be in line with their leading statement.
- For really long blocks, you should put a comment after the close brace identifying the purpose of the block. When you look at the close brace and are not sure where the open brace is, that is a “really long block.” For example:

```
if (condition == true)
{
    // many lines of code including other blocks
    // many lines of code including other blocks
    // many lines of code including other blocks
} // if (condition == true)
```

- No code should appear on the same line as a brace. For example:

```
if (condition == true)
{
    j = k;
    someFunction();
}
m++;
```

### Long Lines

Keep lines to the width displayable on a single screen. Code that is off to the right is easily overlooked, and scrolling horizontally is annoying. When a line is broken, indent the following lines. Try to break the line at a reasonable place, and try to leave the intervening operator at the end of the previous line (as opposed to the beginning of the following line) so that it is clear that the line does not stand alone and that there is more coming.

In C++, functions tend to be much shorter than they were in C, but the old, sound advice still applies. Try to keep your functions short enough to show the entire function on one page.

Tab size should be three or four spaces. Make sure your editor converts each tab to that size.

### switch Statements

Indent switch statements as follows to conserve horizontal space:

```
switch(variable)
{
case ValueOne:
    actionOne();
    break;
case ValueTwo:
    actionTwo();
    break;
default:
    // bad action!
    break;
}
```

### Program Text

You can follow several tips to create easy-to-read code. Code that is easy to read is easy to maintain:

- Use whitespace to help readability.
- Objects and arrays are really referring to one thing. Don't use spaces within object references (., ->, []).
- Unary operators are associated with their operand, so don't put a space between them. Do put a space on the side away from the operand. Unary operators include !, -, ++, --, *, & (for pointers), and (casts), and sizeof.
- Binary operators should have spaces on both sides: +, -, *, /, %, >>, <<, <, >, >=, ==, !=, &, |, ^, !, ?, :, +=, and so on.
- Don't use lack of spaces to indicate precedence (4+ 3*2).
- Put a space after commas and semicolons, not before.
- Parentheses should not have spaces on either side.
- Keywords, such as if, should be set off by a space: if (a == b).
- The body of a comment should be set off from the / / with a space.
- Place the pointer or reference indicator next to the type name, not the variable name. Do this:

```
char* foo;
int& theInt;
```

rather than this:

```
char *foo;
int &theInt;
```

- Do not declare more than one variable on the same line unless they are related.

### Identifier Names

Here are some guidelines for working with identifiers:

- Identifier names should be long enough to be descriptive.
- Avoid cryptic abbreviations.
- Take the time and energy to spell things out.
- Short names (i, p, x, and so on) should be used only where their brevity makes the code more readable and where the usage is so obvious that a descriptive name is not needed.
- The length of a variable's name should be proportional to its scope.
- Make sure identifiers look and sound different from one another to minimize confusion.
- Function (or method) names are usually verbs or verb-noun phrases: search(), reset(), findParagraph(), showCursor(). Variable names are usually abstract nouns, possibly with an additional noun: count, state, windSpeed, windowHeight. Boolean variables should be named appropriately: windowIconized, fileIsOpen.

### Spelling and Capitalization of Names

Spelling and capitalization should not be overlooked when creating your own style. Some tips for these areas include the following:

- Identifiers should be consistent—use mixed case where appropriate. Function names, class, typedef, struct names, data members and locals should begin with a lowercase letter (often called camel case, as in myVariable).
- Enumerated constants should begin with a few lowercase letters as an abbreviation for the enum. For example:

```
enum TextStyle
{
    tPlain,
    tBold,
    tItalic,
    tStrikethrough,
};
```

### Comments

Comments can make it much easier to understand a program. Often, you will not work on a program for several days or even months, while you turn your attention to higher-priority projects. In this time, you can forget what certain code does or why it has been included. Problems in understanding code can also occur when someone else reads your code. Comments that are applied in a consistent, well thought-out style can be well worth the effort. There are several tips to remember concerning comments:

