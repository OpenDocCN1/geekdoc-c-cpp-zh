Experience shows that developers do not like writing comments. Making it more difficult than it is already perceived to be could result in less time being spent in creating comments. Some developers invest a lot of time in formatting their comments. Whether or not this cost leads to any measurable benefit is debatable. However, some of the layouts used can require additional workload (compared to alternative layouts) should they need to be modified. For instance, in the comment

```
1 /* Allocate a local variable of the given size. *
2 * The offset depends on which way the system stack grows. *
3 * (Although the offsets are always positive) *
4 *
5 * If the stack is ascending, we need to *
6 * i. Align on the correct boundary *
7 * ii. The offset of the variable is the current offset *
8 * iii. Increment the offset to allow for this variable *
9 *
10 * If the stack is descending, we *
11 * i. Increment the current offset for this variable *
12 * ii. Align on the correct boundary *
13 * iii. The offset of the variable is the current offset *
14 *
15 * If the stack is descending, the offsets from the frame *
16 * pointer (fp) are negative within the interpreter but *
17 * stored as positive offsets in mcc. Thus aligning *
18 * upwards on mcc's offsets actually aligns downwards in *
19 * memory (which is what we require). *
20 *
21 ********************************************************/
```

the bounding of the text by star characters may be visually appealing (leaving aside the issue of whether any comment is important enough to warrant this degree of visual impact). But maintaining this layout, when the comment is updated, requires additional developer effort. Reducing the expected cost of writing a comment may increase the likelihood that no updates will be made to the contents of existing comments.

```
1 /* Lines can be added to this comment without the need to worry
2 about overrunning the length of the box that contains them,
3 or having to use tab/space as padding to add a terminating *
4 *
5 Existing wording can be edited without having to spend time
6 repositioning all those * characters.
7
8 The contained text is still visually delimited.
9
10 ********************************************************/
```

Comment layout is a complex process[1430] and even the simplest of worthwhile recommendations are likely to be very difficult to enforce automatically (interested readers can find suggestions in other coding guideline documents[926,1331]). The following recommendation is intended to help ensure that existing comments are kept up-to-date.

# Rev 993.1 Comments shall not be laid out in a fashion that requires significant additional effort for developers wanting to modify their contents.

# Visual affects

The presence of comments in source can create visual patterns that distract developers' attention away from patterns that may present in the declarations and statements. In the following example, the aligned comments down the right have the effect of creating two vertical visual groupings. The prominence of the horizontal empty space, separating declarations from statements, is reduced (see Figure 770.2).