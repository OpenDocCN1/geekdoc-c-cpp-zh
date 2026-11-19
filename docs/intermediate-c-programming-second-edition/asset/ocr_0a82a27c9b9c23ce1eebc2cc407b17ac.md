```
}
void Tree_save(TreeNode * tree, FILE * fptr)
{
    if (tree == NULL) { return; }
    unsigned char whichbit = 0;
    unsigned char curbyte = 0;
    Tree_saveHelper(tree, fptr, & whichbit, & curbyte);
    writeBit(fptr, 0, & whichbit, & curbyte);
    padZero(fptr, & whichbit, & curbyte);
    writeByte(fptr, '\n', & whichbit, & curbyte);
}
```

After saving the tree, the original file's length is saved. This is achieved in encodeFile by calling fseek (line 143) to set to the end of the file. Line 144 uses ftell to obtain the file's length. The original file's length is saved by using fwrite (line 146). Lines 150-157 create a mapping table from the ASCII values to the code book's rows. For example, the first row of the table in Figure 27.4 is the letter d. The array ASCII2code uses d's ASCII value (100 in decimal) as the index. The array element at this index stores 0. This means when letter d is seen, the program uses the code stored at row 0 in the code book. Lines 163-178 reads the letters from the original file and replace the letters by their codes stored in the code book.

# 27.4.4.6 writeBit and writeByte Functions

The writeBit function is called when saving only one bit to a file.

```
int writeBit(FILE * fptr, unsigned char bit,
                 unsigned char * whichbit, unsigned char * curbyte)
// * whichbit indicates which bit this is written to
// (0 means leftmost, 7 means rightmost) curbyte is the current byte
// When * whichbit is zero, curbyte is reset
// When * whichbit is 7, this byte is written to the file
// The function returns 1 if a byte is written to the file
// returns 0 if no byte is written, -1 if fwrite fails
{
    if ((* whichbit) == 0) { * curbyte = 0; } // reset the byte
    // shift the bit to the correct location
    unsigned char temp = bit << (7 - (* whichbit));
    * curbyte |= temp; // store the data
    if ((* whichbit) == 7)
    {
        int ret;
        ret = fwrite(curbyte, sizeof(unsigned char), 1, fptr);
        // printf("%c", curbyte); // for debugging
        if ( ret == 1) { value = 1; }
        else { value = -1; }
    }
    * whichbit = ((* whichbit) + 1) % 8;
    return value;
}
```