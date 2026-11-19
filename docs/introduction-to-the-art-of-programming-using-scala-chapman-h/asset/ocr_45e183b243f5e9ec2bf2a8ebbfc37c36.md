If you type in a number before any command in vi, that command will be repeated that number of times. This includes going into an edit mode. So if you type 100 and 'A', any text you add in will be added 100 times when you hit Esc. If that is not what you wanted, you will probably find that the 'u' command comes in handy.

Some commands work well in patterns. For example, if you want to do a find and replace where you look at each instance before doing the replace, you might use '/' to search for the first instance, then use 'cw' to replace the word in question and hit Esc. After that, you use 'n' to move to the next instance of the string and '.' to repeat the 'cw' command if you want to replace that instance. The '.' command is something that would only have minimal value in writing a term paper, but comes in handy a lot more with programming tasks.

There are also a whole set of commands that you invoke by typing a colon. For example, you might have wondered how you save files or how you get out of vi all together. Here are just a few of the colon commands that you might find helpful.

+   - :n - Jump to the n<sup>th</sup> line of the file where n is a number.
+   - :w - Save the file as it is.
+   - :q - Safe quit of vi. This won't work if you have made changes since the last save.
+   - :q! - Unsafe quit of vi. This will quit and throw away any unsaved changes.
+   - :wq - Save the file and quit vi.

You should spend some time getting used to these commands. If you really want to see what vi can do, read the man page. Many students who are new to vi fall into the pit of hitting 'i' as soon as they start up and then using it like Notepad until they are ready to save. This approach ignores all the powerful features of vi and, in the long run, slows you down. Try to get used to hitting Esc whenever you pause in your typing. If nothing else, it will allow you to also hit ':w' so you save your changes frequently. On systems with vim, you can run vimtutor to get a guided tour.

# vi Settings

You can change settings in vi by editing a file in your home directory with the name ".exrc". In particular, you should consider adding this line.

```
set tabstop=2
```

This makes it so that tabs display as four characters. You can use 4 if you want, but the default is 8 which is a bit too large to work well with Scala.

# 2.2 Windows

Based on installation statistics, odds are good that the computer you use most of the time is running some form of Microsoft Windows®. That will not prevent you from programming or doing any of the activities described in this book. One of the advantages of the Scala