You can also specify what type of file you're opening (or creating). If you already specified one of the above modes, just add this as another letter. If you use just one of the letters below on its own, the file opens in Read mode.

+   - `>> t: (Text): Open as a text file, read and write text.`
+   - `>> b: (Binary): Open as a binary file, read and write bytes.`

There are basically two ways to use the open method. With one syntax you assign a variable name to the file, and use this variable name in later code to refer to the file. That syntax is:

```
var = open(filename.txt[,mode])
```

Replace var with a name of your choosing (though it's very common in Python to use just the letter f as the name). Although this method does work, it's not ideal because, after it's opened, the file remains open until you specifically close it using the .close() method. Forgetting to close files can cause the problem of having too many files open at the same time, which can corrupt the contents of a file or cause your app to raise and exception and crash.

After the file is open, there are a few ways to access its content, as we discuss a little later in this chapter. For now, we simply copy everything that's in the file to a variable named filecontents in Python, and then we display this content using a simple print() function. So to open quotes.txt, read in all its content, and display that content on the screen, use this code:

```
f = open('quotes.txt')
filecontents = f.read()
print(filecontents)
```

With this method, the file remains open until you specifically close it using the file variable name and the .close() method, like this:

```
f.close()
```

It's important for your apps to close any files it no longer needs open. Failure to do so allows open file handlers to accumulate, which can eventually cause the app to throw an exception and crash, perhaps even corrupting some of the open files along the way.

Getting back to the act of actually opening the file, though: another way to do this is by using a context manager or by using contextual coding. This method starts with the word with. You still assign a variable name. But you do so near the end of the