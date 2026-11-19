

$(VAL) ./huffman d compressed/King1963.cmp restored/King1963.cmp
.c.o:
$(GCC) $(TESTFLAGS) -c $*.c

clean: # remove all machine generated files
rm -f huffman occur testgen *.o ~ valog
rm -f -r original/input*
rm -f -r compressed restored vlog

它包含几个部分。testgen 部分从第 35 行开始，将字母-出现次数对转换为输入文件。huffman 部分构建可执行文件。最重要的部分是 compress 和 decompress。compress 部分遍历 original 目录中的每个文件并压缩文件。压缩文件和进度报告存储在 compressed 目录中。decompress 部分还将解压缩文件与原始文件进行比较（第 32 行）。这个 Makefile 可以大大减少测试和调试的工作量。

## 27.4.4 压缩

### 27.4.4.1 compress 函数

compress 函数实现了第 27.2 节中描述的五个步骤。

```
int compress(char * infile, char * outfile, char * progressfile)
{
    // steps;
    // 1. count the occurrences of the letters
    // 2. sort in the ascending order
    // 3. build the tree
    // 4. convert the tree into the code book
    // 5. replace the letters by the codes
    // step 1:
    CharOccur chararr [NUMCHAR];
    FILE * pfptr = fopen(progressfile, "w");
    if (pfptr == NULL) // fopen fail
    { return 0; }
    int total = countOccur(infile, chararr, NUMCHAR);
    if (total == 0) // nothing in the file
    { return 0; }
    // step 2:
    qsort(chararr, NUMCHAR, sizeof(CharOccur), compareOccur);
    // save the progress to a file
    printOccur(chararr, NUMCHAR, pfptr);
    // step 3:
    TreeNode * tree = buildCodeTree(chararr, NUMCHAR, pfptr);
    if (tree == NULL)
    { return EXIT_FAILURE; }
    // step 4:
    CodeBook * cbook = malloc(sizeof(CodeBook));
    buildCodeBook(tree, cbook);
printCodeBook(cbook, pfptr);
// step 5:
encodeFile(infile, outfile, cbook, tree);
Tree_destroy(tree);
destroyCodeBook(cbook);
return total;
}
```

countOccur 函数已在第 27.2.1 节中解释。接下来的几节将解释 buildCodeTree、buildCodeBook 和 encodeFile 函数。

### 27.4.4.2 buildCodeTree 函数

buildCodeTree 函数密切反映了图 27.1 中描述的过程。

```
TreeNode * buildCodeTree(CharOccur * chararr, int length, FILE * pfptr)
{
ListNode * head = NULL;
int ind;
// build the list with ascending order
for (ind = 0; ind < length; ind ++)
{
CharOccur * optr = & chararr[ind];
if ((optr -> occur) != 0)
{
head = List_insertChar(head, optr -> ascii, optr -> occur);
}
}
List_print(head, pfptr);
// merge the nodes and build the tree
while ((head -> next) != NULL)
{
TreeNode * tree1 = head -> tnptr;
TreeNode * tree2 = (head -> next) -> tnptr;
TreeNode * tp = Tree_merge(tree1, tree2);
ListNode * p = head;
ListNode * q = head -> next;
head = List_insertTree(q -> next, tp, true);
free (p);
free (q);
}
List_print(head, pfptr);
TreeNode * tree = head -> tnptr;
free (head); // list no longer needed
return tree;
}
```

### 27.4.4.3 List_insertTree 函数

List_insertTree 函数同时用于压缩和解压缩。对于压缩，列表节点应保持出现次数的升序排列。对于解压缩，节点遵循树的后序描述。该函数的第三个参数 order 决定是否对树进行排序。如果 order 为 true，则按升序对节点进行排序，如图 27.1 所示。如果 order 为 false，则新插入的节点始终位于列表开头（第 20 行），如图 27.8 所示。

```
ListNode * List_insertTree(ListNode * head, TreeNode * tn, bool order)
// if order is true, insert in ascending order
// if order is false, insert at the beginning
{
  ListNode * ln = ListNode_create(tn);
  if (head == NULL) // empty list, create first list node
  {
    return ln;
  }
  // insert in the ascending order
  int occur = tn -> occur;
  if ((order == false) ||
      (occur < ((head -> tnptr) -> occur))) // at the beginning
  {
    ln -> next = head;
    return ln;
  }
  // p is always before q
  ListNode * p = head;
  ListNode * q = p -> next;
  // find where to insert, ascending order
  while ((q != NULL) && ((q -> tnptr) -> occur) < occur)
  {
    p = p -> next;
    q = q -> next;
  }
  // does not matter whether q is NULL or not
  p -> next = ln;
  ln -> next = q;
  return head;
}
```

### 27.4.4.4 buildCodeBook 函数

代码簿使用一种结构

```
// CH27: codebook.h
#ifndef CODEBOOK_H
#define CODEBOOK_H
typedef struct
{
  int ** codes;
  int numRow;
  int numCol;
} CodeBook;
#endif
```

第一个属性 codes 是图 27.4 中所示的二维数组。其他两个属性存储数组的大小。buildCodeBook 函数查找叶节点的数量（第 86 行）；这是二维数组的行数。接下来，函数查找树的高度（第 87 行）。列数为高度加一（第 88 行）。第 90-101 行为二维数组分配内存。所有元素均初始化为 -1（第 100 行）。buildCodeBook 函数调用 buildCodeBookHelper 来填充二维数组。

```
static void buildCodeBook(TreeNode * root, CodeBook * cbook)
{
    int numRow = Tree_leaf(root);
    int numCol = Tree_height(root);
    numCol ++; // to accommodate the ending -1
    // column start at 1 because [0] stores the character
    cbook -> numRow = numRow;
    cbook -> numCol = numCol;
    cbook -> codes = malloc(sizeof(int*) * numRow);
    int row;
    for (row = 0; row < numRow; row ++)
    {
        cbook -> codes[row] = malloc(sizeof(int) * numCol);
        int col;
        // initialize to -1
        for (col = 0; col < numCol; col ++)
        {
            cbook -> codes[row][col] = -1;
        }
    }
    row = 0;
    buildCodeBookHelper(root, cbook, & row, 1);
}
```

buildCodeBookHelper 访问树的节点。如果遇到叶节点（第 59 行），则将节点的 ASCII 值存储在第一列（索引为 0）。然后函数移动到下一行。如果树节点不是叶节点，则函数访问左子树（第 66-74 行）和右子树（第 75-82 行）。在访问左子树时，函数查找子树的叶节点数量，并将零填充到行数（第 72 行）。然后函数通过调用自身访问左子节点（第 73 行）。访问右子树遵循类似的过程。

```
static void buildCodeBookHelper(TreeNode * tn, CodeBook * cbook,
                                 int * row, int col)
{
    if (tn == NULL) // nothing to do
    {
        return;
    }
    // is it a leaf node?
    TreeNode * lc = tn -> left;
    TreeNode * rc = tn -> right;
    if ((lc == NULL) && (rc == NULL))
    {
        // finish one code
        cbook -> codes[row][0] = tn -> ascii;
        (* row) ++;
    }
64         return;
65     }
66     if (lc != NULL)
67     {
68         // populate this column of the entire subtree
69         int numRow = Tree_leaf(lc);
70         int ind;
71         for (ind = * row; ind < (* row) + numRow; ind ++)
72         {
73             cbook -> codes[ind][col] = 0;
74             buildCodeBookHelper(lc, cbook, row, col + 1);
75         }
76     }
77     if (rc != NULL)
78     {
79         int numRow = Tree_leaf(rc);
80         int ind;
81         for (ind = * row; ind < (* row) + numRow; ind ++)
82         {
83             cbook -> codes[ind][col] = 1;
84             buildCodeBookHelper(rc, cbook, row, col + 1);
85         }
86     }
```

### 27.4.4.5 encodeFile 函数

此时，代码簿已准备就绪，程序可以通过调用 encodeFile 函数对文件进行编码（即压缩）。

```
131 static void encodeFile(char * infile, char * outfile,
132                         CodeBook * cbook, TreeNode * tree)
133 {
134     FILE * inptr = fopen(infile, "r");
135     if (inptr == NULL)
136     {
137         return;
138     }
139     FILE * outptr = fopen(outfile, "w");
140     if (outptr == NULL)
141     {
142         return;
143     }
144     // save the tree in the output file
145     Tree_save(tree, outptr);
146     // find the length of the file
147     fseek(inptr, 0, SEEK_END);
148     int length = ftell(inptr);
149     // save the file length in the output file
150     fwrite(& length, sizeof(int), 1, outptr);
151     unsigned char newline = '\n';
152     fwrite(& newline, sizeof(unsigned char), 1, outptr);
153     // find each ASCII's index in the code book
154     int ASCII2code[NUMCHAR] = {-1};
155     int numRow = cbook -> numRow;
156     int row;
157     for (row = 0; row < numRow; row ++)
158 {
```

