```
(gdb) up 2
#0 0x808492ba in ArticleCitations::ArticleCitations (this=0xbffff2c4, src=...) at
ArticleCitations.cpp:24
24 mCitations[i] = src.mCitations[i];
```

This output shows that the following line caused a problem:

```
mCitations[i] = src.mCitations[i];
```

Now, use the list command to show the code in the current stack frame around the offending line:

```
(gdb) list
19     mNumCitations = src.mNumCitations;
20     // Allocate an array of the correct size
21     mCitations = new string[mNumCitations];
22     // Copy each element of the array
23     for (size_t i = 0; i < mNumCitations; i++) (
24         mCitations[i] = src.mCitations[i];
25     }
26     }
27
28     ArticleCitations& ArticleCitations::operator=(const ArticleCitations& rhs)
```

In gdb, you can print values available in the current scope with the print command. In order to find the root cause of the problem, you can try printing some of the object member variables. The error happens inside the copy constructor, so checking the value of the src parameter is a good start:

```
(gdb) print src
$3 = (const ArticleCitations &) @0xbffff2b4: {mArticle = "Author with no citations",
mCitations = 0x80d4c00c, mNumCitations = 5}
```

Ah-ha! Here's the problem. This article isn't supposed to have any citations. Why is mNumCitations set to 5? Take another look at the code in readFile() for the case that there are no citations. In this case, it looks like it never initializes mNumCitations and mCitations! They are left with whatever junk is already in those memory locations. In this case, the previous ArticleCitations object had the value 5 in mNumCitations. The second ArticleCitations object must have been placed in the same location in memory and so received that same value. You need to initialize mCitations and mNumCitations, whether or not you actually find any citations in the file. Here is the fixed code:

```
void ArticleCitations::readFile(const string& fileName)
{
    // Code omitted for brevity
    mCitations = nullptr;
    mNumCitations = 0;
    if (count == 0) {
        // Allocate an array of strings to store the citations.
        mCitations = new string[count];
        mNumCitations = count;
        // Clear the previous eof.
        istr.clear();
```