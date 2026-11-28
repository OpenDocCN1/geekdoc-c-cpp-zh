In the source code below, we’ve specified the puts function, but omitted the string. Your job is to type this source code in your editor, and supply the string.

```
```c
#include <stdio.h>

int main()
{
	puts();
	return(0);
}
```
```

Click inside side the parenthesis and type the string argument for the “puts” function. Type a double quote. The editor automatically supplies the closing quote. Type the text of your choice. If the editor does not supply the closing quote, you must type it. Otherwise, the compiler will not see the end of the string, and an ugly error will be generated.

```
```c
#include <stdio.h>

int main()
{
	puts(“This is just an example”);
	return(0);
}
```
```

You can also type the quote even if it is supplied. The Code Block editor is smart enough not to double up. The string that you type will be highlighted in blue. Click save, build, and run. As you can see in the output, it displays the string exactly as you typed.

Adding multiple stdio.h header files when using multiple puts functions in your source code is not required. One is all you need. Also, you can type a single quote within a pair of double quotes. That’s not a problem. Again, remember to end the statement with a semi-colon.

Next, let’s try adding comments to the previous source code example. As what we’ve mentioned previously, comments are text that doesn’t compile. Instead, it is intended for the programmer as a reminder, or just general information.

First, insert a new line at the top of your source code file. Type a slash “/”, and then an asterisk “*” symbol. Traditional C comments start with a slash-asterisk character combination, and end with the asterisk and slash characters.

```
```c
/*
```