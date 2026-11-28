railroad.
don't
.railroad
"Happy days" are here again!
stra'nge
This is (a) clue.
Have I covered enough te-st 000 cases?
.

Note that this test data includes words containing each of the punctuation marks that the program is supposed to remove. It also contains other punctuation marks. It contains punctuation marks at the beginning, middle, and end of various words. Some words have multiple punctuation marks. If this test data is stored in a file named input3.txt, then piping it to stdin produces the following output:

```
ahoover@video> depunct < input3.txt
This
is
a
big
test
[[... long output abbreviated ...]]
000
cases
ahoover@video>
```

Instead of having to retype each of these cases every time the program is modified, this test file can be used repeatedly during development.

Pipelining can also be used to verify the correctness of output. This can be seen using the preceding example. While it is possible to manually peruse the long output and check each word carefully for errors, the manual checking is itself prone to errors. Instead, a second test file can be created as follows:

```
This
is
a
[[... each word manually processed ...]]
000
cases
```

If this data is stored in a file named expected3.txt, then it can be used to verify the correctness of the program as follows: