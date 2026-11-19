
int ascii = cbook -> codes[row][0];
ASCII2code[ascii] = row;
}
// convert the letters from the input and save in the output file
fseek(inptr, 0, SEEK_SET); // go back to the beginning of the file
int count = 0;
unsigned char whichbit = 0;
unsigned char curbyte = 0;
while (!feof(inptr))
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
    printf("count = %d, length = %d\n", count, length);
}
padZero(outptr, & whichbit, & curbyte);
fclose(inptr);
fclose(outptr);
}

The function saves the tree first. The Tree_saveHelper function is the post-order description of the tree. When a leaf node is encountered (line 108), a bit of 1 is saved first (line 110) and then the letter is saved (line 111). If a non-leaf node is encountered, a bit of 0 is saved (line 113).

```
static void Tree_saveHelper(TreeNode * tree, FILE * fptr,
unsigned char * whichbit,
unsigned char * curbyte)
{
    if (tree == NULL) { return; } // left child
    TreeNode * lc = tree -> right; // right child
    TreeNode * rc = tree -> right;
    Tree_saveHelper(lc, fptr, & whichbit, & curbyte);
    Tree_saveHelper(rc, fptr, & whichbit, & curbyte);
    if ((lc == NULL) && (rc == NULL)) // leaf node
    {
        writeBit(fptr, 1, & whichbit, & curbyte);
        writeByte(fptr, tree -> ascii, & whichbit, & curbyte);
    }
    else { writeBit(fptr, 0, & whichbit, & curbyte); }
}
```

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

After saving the tree, the original file's length is saved. This is achieved in encodeFile by calling fseek (line 143) to set to the end of the file. Line 144 uses ftell to obtain the file's length. The original file's length is saved by using fwrite (line 146). Lines 150-157 create a mapping table from the ASCII values to the code book's rows. For example, the first row of the table in Figure 27.4 is the letter d. The array ASCII2code uses d's ASCII value (100 in decimal) as the index. The array element at this index stores 0. This means when letter d is seen, the program uses the code stored at row 0 in the code book. Lines 163-178 read the letters from the original file and replace the letters by their codes stored in the code book.

### 27.4.4.6 writeBit and writeByte Functions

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

```
int writeByte(FILE * fptr, unsigned char onebyte,
              unsigned char * whichbit, unsigned char * curbyte)
{
    int iter;
    for (iter = 0; iter < 8; iter ++)
    {
        unsigned char bit = ((onebyte & 0x80) != 0);
        if (writeBit(fptr, bit, & whichbit, & curbyte) == -1) { return -1; }
        onebyte <<= 1;
    }
    return 1;
}
```

The writeByte function writes one byte to the compressed file. This is used for the letters and the newlines.

### 27.4.7 padZero Function

This function fills the unused bits by zeros. The function writes 0 (one bit) until all bits of the current byte are used.

```
int padZero(FILE * fptr, unsigned char * whichbit,
              unsigned char * curbyte)
{
    int rtv;
    while ((* whichbit) != 0)
    {
        rtv = writeBit(fptr, 0, & whichbit, & curbyte);
        if (rtv == -1) { return -1; }
    }
    return rtv;
}
```

### 27.4.5 Decompression

The process to decompress a file follows the description in Section 27.3.

### 27.4.5.1 decompress Function

The decompress function follows three steps: (1) reads the tree, (2) reads the original file's length, and (3) replaces the codes by the letters.

```
int decompress(char * infile, char * outfile, char * progressfile)
{
    // steps:
    // 1. read the tree
    // 2. read the length
    // 3. convert the codes to the letters
    FILE * pfptr = fopen(progressfile, "w");
    if (pfptr == NULL) // fopen fail
    {
        return 0;
    }
```

```
FILE * infptr = fopen(infile, "r");
if (infptr == NULL)
{
    return 0;
}
TreeNode * tree = restoreCodeTree(infptr, pfptr);
Tree_print(tree, 0, pfptr);
int length;
if (fread(&length, sizeof(int), 1, infptr) != 1)
{
    fprintf(pfptr, "wrong format\n");
}
fprintf(pfptr, "%d\n", length);
unsigned char newline;
if (fread(&newline, sizeof(unsigned char), 1, infptr) != 1)
{
    fprintf(pfptr, "wrong format\n");
}
if (newline != '\n')
{
    fprintf(pfptr, "wrong format\n");
}
decodeFile(infptr, outfile, length, tree);
fclose(infptr);
fclose(pfptr);
Tree_destroy(tree);
return length;
}
```

### 27.4.5.2 restoreCodeTree Function

This function follows the explanation in Figure 27.8. It reads one bit from the compressed file (line 137). If this bit is one, the function reads one byte as the letter. A new tree node is created (line 143) to store this letter. This tree node is added to the list (line 145). The third argument of `List_insertTree` is `false` and this node is inserted at the beginning (i.e., not sorted). If the bit is 0 (line 147), the function takes the most recently added two nodes (lines 154 and 155) and makes them share the same parent (line 156). When the same numbers of bit 1 and bit 0 are read (lines 164-165), the tree is fully built. If the last byte has unused bits, the function removes these unused bits (line 164). The next byte should be newline (line 171).

```
TreeNode * restoreCodeTree(FILE * infptr, FILE * pfptr)
{
    bool finished = false;
    int numOne = 0;
    int numZero = 0;
    unsigned char bit;
    unsigned char byte;
    unsigned char whichbit = 0;
    unsigned char curbyte = 0;
    ListNode * head = NULL;
    while (finished == false)
    {
        readBit(infptr, & bit, & whichbit, & curbyte);
        if (bit == 1)
        {
            numOne ++;
            readByte(infptr, & byte, & whichbit, & curbyte);
```

```
// printf("%l%c\n", byte);
TreeNode * tn = Tree_create(byte, -1); // occur does not matter
fprintf(pfptr, "%c", byte);
head = List_insertTree(head, tn, false);
}
if (bit == 0)
{
    numZero ++;
    fprintf(pfptr, "0");
    if ((head != NULL) && ((head -> next) != NULL))
    {
        // merge the most recent two tree nodes
        TreeNode * tree1 = head -> tnptr;
        TreeNode * tree2 = (head -> next) -> tnptr;
        TreeNode * tp = Tree_merge(tree2, tree1); // note the order
        ListNode * p = head;
        ListNode * q = head -> next;
        head = List_insertTree(q -> next, tp, false);
        free (p);
        free (q);
    }
}
if (numOne == numZero)
{
    finished = true;
}
TreeNode * tree = head -> tnptr;
free (head);
removePad(infptr, & whichbit, & curbyte);
readByte(infptr, & byte, & whichbit, & curbyte); // should be '\n'
if (byte != '\n')
{
    printf("wrong format\n");
}
fprintf(pfptr, "\n");
return tree;
}
```

### 27.4.5.3 readBit and readByte Functions

The readBit and readByte functions are similar to the writeBit and writeByte functions. If the bit is the first bit in a byte (line 55), one byte is read from the file (line 58). Otherwise, the function reuses the byte that has already been read and is stored in curbyte. The function shifts the byte by the correct amount to obtain the bit (line 62). The readByte function reads eight bits to obtain one byte.

```
int readBit(FILE * fptr, unsigned char * bit,
            unsigned char * whichbit, unsigned char * curbyte)
{
    int ret = 1;
    if ((* whichbit) == 0)
    {
        // read a byte from the file
```
