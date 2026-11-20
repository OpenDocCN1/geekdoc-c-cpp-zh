Variable names can't start with any numbers. To be perfectly honest, I'm not sure why this case breaks the compiler, but it does seem to be related to why numbers alone can't be used as variable names.

```
int $;
```

```
int $;
int this-that;
int (^^);
```

Most special characters also have meanings, and are reserved for other uses. For instance, in C# the minus or dash character (-) is used for subtraction; in this case C# may think you're trying to subtract that from this. Keywords. You should remember, are also invalid variable names as they already have a special meaning for C#. In MonoDevelop, you might notice that the word this is highlighted, indicating that it's a keyword. Spaces in the middle of a variable are also invalid.

```
int spaces are bad;
```

Most likely, adding characters that aren't letters will break the compiler. Only the underscore and letters can be used for identifier names. As fun as it might be to use emoticons for a variable, it would be quite difficult to read when in use with the rest of the code.

```
int ADifferenceInCase;
int adifferenceincase;
```

The two variables here are different. Case-sensitive languages like C# do pay attention to the case of a character; this goes for everything even when calling things by name. Considering this, A is different from a.

> NOTE: Trained programmers are often taught a variation of naming conventions, which yields easier-to-read code. Much of this is dependent on scope, which we will discuss in Section 4.4.4. There are also conventions which always prefix variable names with an indication of what sort of data is stored by that variable.

As a programmer, you need to consider what a variable should be named. It must be clear to you and anyone else with whom you'll be sharing your work with. You'll also be typing your variable name many times, so they should be short and easy to remember and type.

The last character we discuss here is the little strange @ or at. The @ can be used only if it's the first character in a variable's name.

```
int @home;
int noone@home;
int nobodyhome@;
```

In the second variable declared here we'll get an error. Some of these less regular characters are easy to spot in your code. When you have a long list of variables it's sometimes best to make them stand out visually. Some classically trained programmers like to use an underscore to indicate a class scope variable. The underscore is omitted in variables which exist only within a function. You would find the reason for the old rule regarding @ when you use int, which is reserved as a keyword. You're allowed to use Int .int, after which you can assign @int any integer value. However, many programmers tend to use MyInt, mint, or _int instead of @int based on their programming upbringing.