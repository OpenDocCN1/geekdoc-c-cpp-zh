![](bbox=[0.23, 0.08, 0.76, 0.15])

Figure 10.3. Substituting the two-step procedure for file matching with a shorter form.

Let us seek some inspiration from the idea of glob patterns.1 Globbing is a functionality offered by several shells (that is, command line interpreters, like bash in Unix or cmd.exe under Windows) that deals with a particular form of pattern matching for file names and even whole paths. It is probable that anyone who has had experience writing commands in a shell, will have used the two most common patterns of a glob:

+   - the question mark ? denoting the appearance of any character just once and
+   - the star * denoting the appearance of zero or more characters (any characters).

A couple of examples from the authors' disk drive, while working on this book:

```
$ ls *.tex
chapter-file.tex chapter-path.tex unicode-math-add.tex
chapter-iter.tex scalabook.tex unicode-math.tex
```

```
$ ls ?nicode*.tex
unicode-math-add.tex unicode-math.tex
```

The patterns we can formulate based on globbing are not as powerful as regular expressions, but they are very handy on occasion. Everyday programming has proven them to be invaluable.

Now, it would be great just to say cwd glob "*.scala" and get all the files under cwd with a scala suffix in their names. Then, our little figure would look something like Figure 10.3.

Again, as in Figure 10.1, we are hiding any criteria that will be used while globbing. They are, in a way, absorbed in the globbing action. Initially, we used find and constrained it to a maxdepth of one. In our introduction of the glob patterns, we used the ls command, which by default operates to a maximum depth of one. Clearly, the ability of find to operate as deep as possible reflects a much different requirement than just listing the direct children of a folder. The difference in requirements is aligned with the fact that a simple, straight combination of children and filter cannot do the job for folder hierarchy depths of more than

1 See the wikipedia entry at http://en.wikipedia.org/wiki/Glob_(programming). Under Unix, there is also the fnmatch C library call that tests whether a filename or pathname matches a shell-style pattern, that is a glob pattern.