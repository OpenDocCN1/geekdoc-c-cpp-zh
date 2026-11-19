```
int ascii = cbook -> codes[row][0];
ASCII2code[ascii] = row;
}
// convert the letters from the input and save in the output file
fseek(inptr, 0, SEEK_SET); // go back to the beginning of the file
int count = 0;
unsigned char whichbit = 0;
unsigned char curbyte = 0;
while ( ! feof(inptr))
{
    int ch = fgetc(inptr);
    if (ch != EOF)
    {
        row = ASCII2code[ch];
        int col = 1;
        while (cbook -> codes[row][col] != -1)
        {
            writeBit(outptr, cbook -> codes[row][col],
            & whichbit, & curbyte);
            col ++;
        }
        count ++;
    }
}
if (count != length)
{
    printf("count = %d, length = %d\n", count, length); }
padZero(outptr, & whichbit, & curbyte);
fclose (inptr);
fclose (outptr);
}
```

The function saves the tree first. The Tree_saveHelper function is the post-order description of the tree. When a leaf node is encountered (line 108), a bit of 1 is saved first (line 110) and then the letter is saved (line 111). If a non-leaf node is encountered, a bit of 0 is saved (line 113).

```
static void Tree_saveHelper(TreeNode * tree, FILE * fptr,
unsigned char * whichbit,
unsigned char * curbyte)
{
    if (tree == NULL) { return; } // left child
    TreeNode * lc = tree -> right; // right child
    TreeNode * rc = tree -> right;
    Tree_saveHelper(lc, fptr, whichbit, curbyte);
    Tree_saveHelper(rc, fptr, whichbit, curbyte);
    if ((lc == NULL) && (rc == NULL)) // leaf node
    {
        writeBit(fptr, 1, whichbit, curbyte);
        writeByte(fptr, tree -> ascii, whichbit, curbyte);
    }
    else { writeBit(fptr, 0, whichbit, curbyte); }
}
```