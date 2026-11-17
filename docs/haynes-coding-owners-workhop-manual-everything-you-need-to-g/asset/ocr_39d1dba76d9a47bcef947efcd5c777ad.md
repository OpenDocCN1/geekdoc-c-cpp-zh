you need are: access to a text editor, and access to the command line (usually via a program known as the Terminal). You should be able to find both of them in your program menu. In the text editor, create a file with the following contents:

```
```
print("Test")
```
```

Save this as 'test.py' on your desktop. Then open a terminal window and enter the following:

```
```
cd Desktop
python3 test.py
```
```

All being well, the word 'Test' should appear. If not, you may need guidance for your specific Linux distribution, so try your distro's website or ask a question on www.linuxquestions.org/questions/ to get help.

The process is similar on a Raspberry Pi in desktop mode – but if you're accessing your Pi over the network via SSH, you can use the Nano text editor to write and save programs. To learn how to use Nano, search the web for a guide – there's a good one at http://tinyurl.com/7djaprl.

# Text editor options

We've covered the no-frills text editors included by default with operating systems here, but as your Python skills develop, you may want to investigate other editors with more advanced features. These include syntax highlighting (so your code looks colourful and easier to read, like in the listings in this book), auto-completion (so you don't have to type full commands each time) and other goodies. For Windows users, we recommend Notepad++ (https://notepad-plus-plus.org/), a free and open-source editor designed for programmers. If you're using a Mac, some options include Sublime Text (www.sublimetext.com/) and Smultron (www.smultronit.com/). And on Linux, the two most popular advanced editors are Emacs and Vim – you'll find them in their package manager. They take a while to learn, so you'll have to consult some online tutorials, but the results are worth it!

# SETTING UP What error messages mean

So now you're set up to write, save and run Python programs. But before we get into the coding, let's look at a few common error messages so you know how to deal with them in the future. Firstly:

```
```
can't open file 'test.py': [Errno 2] No such file or directory
```
```

This simply means that Python cannot find the file that you specified – in this case, 'test.py'. Either you haven't saved 'test.py' anywhere, or the file has a different name like 'test.py.txt', or you are not running Python in the same directory as where you saved it. (Remember the 'cd' command earlier, to switch into the same place where the 'test.py' file is.)

If you're struggling to get into the directory where you saved your file, try searching the web for an introduction to the command line for your specific operating system.

Ultimately, though, you should only need the 'cd' command to move around before running Python.

```
```
SyntaxError: unexpected character after line continuation character
```
```

In this case, you may have not saved your Python program as plain (ASCII) text, but rather a specific word processor format such as Rich Text Format or an office suite format. Always make sure that your Python programs are stored as plain text.

```
```
can't open file 'test.py': [Errno 13] Permission denied
```
```

This should very rarely happen, but if it does, you don't have read access to the 'test.py' file that you created. You will need to use your operating system's file manager to enable read access for the user you're logged in as – see your operating system's documentation for details.