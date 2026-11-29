various types of signatures, hash values, and CRC values. Utilizing these features, PatchDiff2 creates three lists of functions titled *Identical Functions*, *Unmatched Functions*, and *Matched Functions*. Each of these lists is displayed in a new tabbed window opened by PatchDiff2.

The *Identical Functions* list contains the list of functions that PatchDiff2 deems to be identical in both databases. From an analysis point of view, these functions are likely to be uninteresting because they contribute nothing to the changes that produced the patched version of the binary.

The *Unmatched Functions* list shows functions from both databases that do not appear to be similar to one another according to the metrics applied by PatchDiff2. In practice, these functions have either been added to the patched version, removed from the unpatched version, or are too similar to other functions within the same binary to be able to distinguish them from corresponding functions in the second binary. With careful manual analysis it is often possible to match pairs of functions within the Unmatched Functions list. As a general rule of thumb, it is a good idea to manually compare the structure of functions that have similar numbers of signatures. To facilitate this, it is best to sort the list based on the *sig* column so that functions with similar numbers of signatures are listed near one another. The first few lines of an unmatched functions list sorted on *sig* are shown here.

| File | Function name | Function address | Sig | Hash | CRC |
| :--: | :------------ | :--------------: | :-- | :--- | :-- |
| 1 | sub_7CB25FE9 | 7CB25FE9 | 000000F0 | F4E72678 | 411C3DCC |
| 1 | sub_7CB6814C | 7CB6814C | 000000F0 | F4E72678 | 411C3DCC |
| 2 | sub_7CB6819A | 7CB6819A | 000000F0 | F4E72678 | 411C3DCC |
| 2 | sub_7CB2706A | 7CB2706A | 000000F0 | F4E72678 | 411C3DCC |

It is clear that the two functions from file one are related to the two functions from file two; however, PatchDiff2 is unable to determine how to pair them up. It is not uncommon to see multiple functions with identical structures in binaries that make use of the C++ *standard template library* (*STL*). If you are able to manually match a function from one file to its corresponding function in the other file, you may use PatchDiff2's *Set Match* feature (available on the context-sensitive menu) to choose one function in the list and match it to a second function in the list. Figure 22-1 shows the *Set Match* dialog.

![](bbox=[0.24, 0.62, 0.55, 0.78])

Figure 22-1: *Manually matching functions with PatchDiff2*