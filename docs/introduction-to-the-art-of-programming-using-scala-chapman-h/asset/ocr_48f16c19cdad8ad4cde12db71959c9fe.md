> tells `rm` or `cp` to recursively run down into a directory and either remove or copy all of its contents. This is very helpful if you want to copy a directory that has a lot of things in it. It can also be of great help if you want to remove such a directory. Remember to tread carefully though. Using `rm` with the `-r` flag has the possibility to wipe out a lot of files that you might have wanted to keep around. The command below uses `-r` with a copy to copy over an entire directory and all of its contents to the current directory.
> 
> ```
> mlevis@mlevis-laptop:~/Desktop$ cp -r . ../Music/ .
> ```

The last thing you might want to do with your files is actually look at what is in them. There are many ways to do this. Indeed, a big part of most of the programs you have on your computer is the ability to let you view the contents of specific types of files. The commands we will consider here work best with plain text files. We will be dealing with a lot of those in this book. The most basic way to look at such a file is with the `cat` command, which simply prints the contents of one or more files to standard output. A step above that is the `more` command which will display one screen at a time and let you move down one line by hitting enter or a whole screen by hitting space. You can also search for things by typing what you want to search for after pressing `/`. Yet another step up is the `less` command, which allows you to move around freely using arrow keys or page-up and page-down as well as search as you could with `more`.

# 2.1.1.3 Helpful Tips

Many people who are not familiar with the command-line are initially turned off a bit by the amount of typing they have to do. People who use command-line all the time do not necessarily like typing more, they know more tricks to do things with the keyboard that do not require a lot of typing. Here are some handy tricks to help you use the command-line more efficiently.

Typing in complete file names can be tedious and worse, is often error prone. If you mistype something it will not work and you have to enter the whole thing again. Worse, it might work and do something you did not really want to do. Because of this, tab completion is probably the most helpful feature you will find in your command-line environment. If you type in the first few letters of a file or directory then hit Tab, the shell will fill in as many characters as it can. If there is only one file that starts that way, it will give you the whole file. If there is more than one, it will fill in as much as it can until it gets to a point where you have to make a choice. If you double tab it will print out the different options that fit. You should try this by going back to your home directory (remember you can do this at any time by typing in `cd` and hitting enter without giving it a directory) and then typing `cd De` and hitting Tab. Odds are good that the word `Desktop` will be completed for you with a `/` at the end because it is a directory. Use `ls` to see if there are two files/directories that start with the same first few letters. Type in `cat` followed by the first two letters and hit Tab. The shell will complete as much as it can then stop. Hit Tab twice quickly and it will show you the different options. It might look something like this.

```
mlevis@mlevis-laptop:~$ cd Do
Documents/ Downloads/
```