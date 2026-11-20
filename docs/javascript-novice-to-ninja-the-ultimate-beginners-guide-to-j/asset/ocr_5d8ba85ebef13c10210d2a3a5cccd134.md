operations. For example, say you were looking for any word ending in “ing”, you could use the regular expression /[a-zA-Z]+ing$/ .

If that example looks a bit confusing, don’t worry, it will become clear as we move through this section. Regular expressions can look a little strange; in fact, they’re something of a dark art that could easily fill a whole book! They are certainly useful when manipulating text strings, though, so we’ll introduce some of the basics here and recommend that you carry out further reading once you’ve finished this book.

Here are a couple of resources for the curious:

+   - Online Regex Tester
+   - Regular Expressions 101
+   - Mastering Regular Expressions by Jeffrey Fried
+   - Regular Expressions Info

# Creating Regular Expressions

There are two ways to create a regular expression. The first, and preferred way, is to use the literal notation of writing the regular expression between forward slashes that we’ve already seen:

```
const pattern = /[a-zA-Z]+ing$/;
```

Alternatively, you can create a new instance of the RegExp object using the new operator and a constructor function:

```
const pattern = new RegExp( '[a-zA-Z]+ing' );
```