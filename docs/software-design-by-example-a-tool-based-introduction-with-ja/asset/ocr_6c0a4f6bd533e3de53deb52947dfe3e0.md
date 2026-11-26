![](bbox=[0.3, 0.06, 0.7, 0.16])

# Figure 5.2: Processing files as streams of chunks.

![](bbox=[0.25, 0.23, 0.75, 0.43])

# Figure 5.3: Organization of backup file storage.

# 5.2 How can we back up files?

Many files only change occasionally after they're created, or not at all. It would be wasteful for a version control system to make copies each time the user wanted to save a snapshot of a project, so instead our tool will copy each unique file to something like `abcd1234.bck`, where `abcd1234` is a hash of the file's contents. It will then store a data structure that records the filenames and hash keys for each snapshot. The hash keys tell it which unique files are part of the snapshot, while the filenames tell us what each file's contents were called when the snapshot was made (since files can be moved or renamed). To restore a particular snapshot, all we have to do is copy the saved `.bck` files back to where they were (Figure 5.3).

We can build the tools we need to do this using promises (Chapter 3). The main function creates a promise that uses the asynchronous version of `glob` to find files and then:

+   1. checks that entries in the list are actually files;
+   2. reads each file into memory; and
+   3. calculates hashes for those files.

```
import fs from 'fs-extra-promise'
import glob from 'glob-promise'
import crypto from 'crypto'

const hashExisting = (rootDir) => {
```