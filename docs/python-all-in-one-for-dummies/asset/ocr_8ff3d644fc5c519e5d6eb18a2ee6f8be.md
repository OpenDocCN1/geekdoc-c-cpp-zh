Running this code could produce another strange error message, worded something like this:

```
UnicodeDecodeError: 'charmap' codec can't decode byte 0x81 in position 45:
character maps to <undefined>
```

What the heck is going on here?

The first problem is caused because the file type is .jpg, a graphic image, which
means the file is a binary file, not a text file. To open a .jpg file, you need b in the
mode. Or use rb, which means read binary, like this:

```
with open('happy_pickle.jpg', 'rb') as f:
    filecontents = f.read()
print(filecontents)
```

Running this code doesn't generate an error. But what it does display doesn't look
anything like the actual picture:

```
\x07~\xba\xbe\x7d\x2d\x8c\x90\x80\xde\xbd\xba\x88\x121+\xcxa\xff\x7e\xaa\x5a\x96^\xb8\xd1\x89
\xf7\xcde\xb4\xf7\x98\x7c\xf4\x6d\xc1\xc1\xd8\xa6\x9d\xb5\x8b\x1c\x86\xaa\x83
\x19\x17\xa6\x6e\x99\x94\x9c\x1g\x14\xab\xbb\xdd\x8e\xa0\xa0\xcc\xcc\x88\x8a\x3
\x8b\x8c\x0e\xb6\xb1\x3\x3\xa3\xd1\x91\xb8\xbd\x2f\x97\xdf\xcc\xf4\xef\xf1\xc0
\x7d\x7c\x1e\xf6\x4f\xb4\xd7\x03\x03
```

If we open happy_pickle.jpg in a graphics app or in VS Code, it looks nothing like
that gibberish. Instead, it looks like Figure 1-3.

![](bbox=[0.262, 0.601, 0.732, 0.812])

FIGURE 1-3: How happy_pickle.jpg is supposed to look.

So why does the file look so messed up in Python? The print() function displays
the raw bytes that make up the file. Displaying raw bytes isn't a problem or an
issue; it's just not a good way to work with a .jpg file right now.