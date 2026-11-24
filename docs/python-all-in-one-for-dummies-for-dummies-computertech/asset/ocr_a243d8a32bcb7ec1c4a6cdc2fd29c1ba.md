![](bbox=[0.206, 0.053, 0.597, 0.318])

FIGURE 7-2: The contents of the people.csv file in Excel (top) and a text editor (bottom).

So it’s simple. The first line of code opens the file named people.csv. The second line of code shows the filename (people.csv) on the screen. Running that simple showfilecontents.py app (by right-clicking its name in VS Code and choosing Run Python File in Terminal) shows people.csv on the screen — assuming there is a file named people.csv in the folder to open. This assumption is where exception handling comes in.

Suppose that for reasons beyond your control, the file named people.csv isn’t there because someone or some automated procedure failed to put it there, or because someone accidentally misspelled the filename. It’s easy to accidentally type, say, .cvs rather than .csv for the filename, as in Figure 7-3. If that’s the case, running the app raises an exception (which in English means “displays an error message”), as you can see in the terminal in that same image. The exception reads

```
Traceback (most recent call last):
  File "c:\\Users\\acips\\on\\Desktop\\exceptions\\showfilecontents.py", line 2,
    in <module>
      thefile = open('people.csv')
FileNotFoundError: [Errno 2] No such file or directory: 'people.csv'
```

The Traceback is a reference to the fact that if there were multiple exceptions, they’d all be listed with the most recent being listed first. In this case, there is just one exception. The File part tells you where the exception occurred, in line 2 of the file named showfilecontents.py. The part that reads

```
thefile = open('people.csv')
```