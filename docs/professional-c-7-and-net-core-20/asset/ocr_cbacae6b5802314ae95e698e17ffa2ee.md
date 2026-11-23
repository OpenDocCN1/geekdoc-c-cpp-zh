points to the new String object. The old String object is now unreferenced—there are no variables that refer to it—so it will be removed the next time the garbage collector comes along to clean out any unused objects in your application.

By itself, that isn't look too bad, but suppose you wanted to create a simple encryption scheme by adding 1 to the ASCII value of each character in the string. This would change the string to Ifmmp!qpsn bmm ujf qfqgqf bu Xpyp! Qsftf. Xf ep ipqf zpv kopfx uijt cppl bt nvdi bt xf xkfopfze xajuojoh ju. Several ways of doing this exist, but the simplest (and if you are restricting yourself using the String class) almost certainly the most efficient way is to use the String.Replace method, which replaces all occurrences of a given substring in a string with another substring. Using Replace, the code to encode text looks like this (code file StringSample/Program.cs):

```
string greetingText = "Hello from all the people at Wrox Press. ";
greetingText += "We do hope you enjoy this book as much as we " +
"enjoyed writing it.";
Console.WriteLine("Not encoded:\n {0}", greetingText);
for(int i = 'a'; i>='a'; i--)
{
    char oldi = (char)i;
    char newl = (char)(i+1);
    greetingText = greetingText.Replace(oldi, newl);
}
for(int i = 'Z'; i>='A'; i--)
{
    char oldi = (char)i;
    char newl = (char)(i+1);
    greetingText = greetingText.Replace(oldi, newl);
}
Console.WriteLine("Encoded:\n {0}", greetingText);
```

> NOTE Simply, this code does not change Z to A or z to a. These letters are encoded to [ and ], respectively.

In this example, the Replace method works in a fairly intelligent way, to the extent that it won't create a new string unless it actually makes changes to the old string. The original string contained 23 different lowercase characters and three different uppercase ones. The Replace method will therefore have allocated a new string 26 times in total, with each new string storing 103 characters. That means because of the encryption process, there will be string objects capable of storing a combined total of 2,678 characters now sitting on the heap waiting to be garbage collected! Clearly, if you use strings to do text processing extensively, your applications will run into severe performance problems.

To address this kind of issue, Microsoft supplies the System.Text.StringBuilder class. StringBuilder is not as powerful as String in terms of the number of methods it supports. The processing you can do on a StringBuilder is limited to substitutions and appending or removing text from strings. However, it works in a much more efficient way.

When you construct a string using the String class, just enough memory is allocated to hold the string object. The StringBuilder, however, normally allocates more memory than is needed. You, as a developer, have the option to indicate how much memory the StringBuilder should allocate, but if you do not, the amount defaults to a value that varies according to the size of the string with which the StringBuilder instance is initialized. The StringBuilder class has two main properties:

+   - Length—Indicates the length of the string that it contains
+   - Capacity—Indicates the maximum length of the string in the memory allocation