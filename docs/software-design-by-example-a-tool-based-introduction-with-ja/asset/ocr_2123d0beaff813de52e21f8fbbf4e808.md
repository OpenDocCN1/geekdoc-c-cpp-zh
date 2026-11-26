# 1.3 How are these lessons laid out?

We display JavaScript source code like this:

```
for (const thing in collection) {
    console.log(thing)
}
```

Unix shell commands are shown like this:

```
for filename in *.dat
do
    cut -d , -f 10 $filename
done
```

and data and output like this:

```
Package,Releases
0,1
0-0,0
0-0-1,1
00print-lol,2
00smallinux,0
01changer,0
```

We occasionally wrap lines in source code in unnatural ways to make listings fit the printed page, and sometimes use ... to show where lines have been omitted. Where we need to break lines of output for the same reason, we end all but the last line with a single backslash \\. The full listings are all available in our Git repository10 and on our website11.

Finally, we write functions as functionName rather than functionName(); the latter is more common, but people don't use objectName{} for objects or arrayName[] for arrays, and the empty parentheses makes it hard to tell whether we're talking about "the function itself" or "a call to the function with no parameters".

# 1.4 How did we get here?

In the early 2000s, the University of Toronto asked Greg Wilson12 to teach an undergraduate course on software architecture. After delivering the course three times he told the university they should cancel it: between them, the dozen textbooks he had purchased with the phrase "software architecture" in their titles devoted a total of less than 30 pages to describing the designs of actual systems.