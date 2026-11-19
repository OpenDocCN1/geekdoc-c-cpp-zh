
每个节点的两棵子树高度差永远不超过 1。其高度为 O(log n)。图 2.25 展示了一棵有根树、一棵二叉树、一棵满二叉树和一棵平衡二叉树。

二叉搜索树以这种方式存储数据：它将键（用于索引数据）保持在有序状态，因此数据搜索将快得多。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_124_0.png)

图 2.25. 二叉树。

向二叉搜索树插入数据时，最简单的算法是

- 1) 如果树为空，则将第一个数字作为根节点插入；
- 2) 如果树不为空：
  - a. 如果传入的数字小于当前节点的键，则使用递归将数字插入左子树；
  - b. 如果传入的数字大于或等于当前节点的键，则使用递归将数字插入右子树。

使用这种简单的插入算法，二叉搜索树将不会保持平衡。在最坏情况下，当输入数字已排序时，树将变成链表。图 2.26 展示了一棵不平衡的二叉搜索树和一棵平衡的二叉搜索树。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_124_1.png)

图 2.26. 二叉搜索树和平衡二叉搜索树。

为了在插入时保持二叉搜索树的平衡，必须应用一个更复杂的算法。红黑树是一种尝试在插入过程中保持树平衡的数据结构，是算法课程中的一个主题。

由于数据搜索的频率高于数据插入，因此使搜索速度快于插入速度至关重要。不同数据结构上搜索算法的复杂度列表如下：

- 对存储在数组或链表中的数据进行线性搜索的复杂度为 O(n)。
- 如果二叉树是平衡的，二分搜索的复杂度为 O(log n)。
- 如果二叉树不平衡，二分搜索的复杂度为 O(n)。

以下代码展示了二叉搜索树搜索和插入的简单实现，其中常用函数 main 和 branching 与链表部分讨论的类似。

```c
#include <stdio.h>
#include <string.h>
#include <stdlib.h> // used by malloc
#include <time.h>
struct treeNode {
 int data;
 struct treeNode *left, *right; // pointers to left and right
} *root = 0; //root is a global pointer to the root entry
void branching(char); // function forward declaration
void insertion();
struct treeNode* search(struct treeNode *, int);
void traverse(struct treeNode *);
main() { // print a menu for selection
 char ch = 'i';
 srand( (unsigned)time( 0 ) ); // Use current time as seed
 while ( ch != 'q') {
 printf("Enter your selection\n");
 printf(" i: insert a new entry\n");
 printf(" s: search an entry\n");
 printf(" t: traverse the tree and print\n");
 printf(" q: quit \n");
 fflush(stdin); // flush the input buffer
 ch = tolower(getchar());
 branching(ch);
 }
}
void branching(char c) { // branch to different tasks
 int key;
 switch(c) {
 case 'i':
 insertion(); // Not passing root, but use it as global
 break;
 case 's':
 printf("Enter the key to search\n");
 scanf("%d", &key);
 search(root, key); // root call-by-value
 break;
 case 't':
 traverse(root); // print all data
 break;
 default:
 printf("Invalid input\n");
 }
}

struct treeNode * search(struct treeNode *top, int key) {
 struct treeNode *p = top;
 if (key == p->data)
 printf("data = %d\n", p->data);
 if (key <= p->data)
 if (p->left == 0) return p;
 else search(p->left, key);
 else {
 if (p->right == 0) return p;
 else search(p->right, key);
 }
}
```

删除比插入和搜索更复杂。需要考虑三种情况，如图 2.27 所示，其中阴影节点是要删除的节点。

![](img/2d62ff58ee858b9744f03ead2bbceaf2_126_0.png)

图 2.27. 节点删除的三种情况。

情况 1：如果要删除的节点是叶子节点，则可以简单地删除该节点。

情况 2：如果要删除的节点只有一个子节点，我们可以将父节点链接到子节点。

情况 3：如果要删除的节点 X 有两个子节点，我们可以使用搜索函数找到 Y，即 X 的后继节点，也就是比 X 小的最大节点。我们用 Y 替换 X。然后，问题变成了从树中删除 Y。我们重复同样的过程，删除 Y 时有三种可能的情况。在图 2.27 的示例中，Y 属于情况 2，我们可以使用节点 14 替换 13。

## 2.8.8 格雷码生成

格雷码以 Frank Gray 命名，也称为反射二进制码，是一种二进制编码系统，其中两个连续值仅在一位上不同。格雷码最初设计用于防止机电开关产生虚假输出。今天，格雷码广泛用于促进数字通信（如数字地面电视和某些有线电视系统）中的错误纠正。

格雷码的主要特点是，n 位格雷码可以从 (n-1) 位代码构建，过程如图 2.28 所示。

遵循四步抽象方法，我们可以按以下 4 步制定问题及其解决方案：

- 1. 制定大小为 n 的问题。
  char *gcode(int n); // 将返回 n 位格雷码数组

- 2. 找到停止条件和相应的返回值。
  如果 n = 1，返回数组 {'0', '1'}；

- 3. 制定大小为 (n-1) 的问题，假设已找到大小为 (n-1) 问题的 gcode。
  gcode(n-1) 将返回 (n-1) 位格雷码

- 4. 构建大小为 n 的问题的解决方案。
  part1 = gcode(n-1);
  part2 = reverse(part1)
  将 '0' 左侧追加到 part1 中的每个项
  将 '1' 左侧追加到 part2 中的每个项
  返回：part1 和 part2

| n=1 | n=2 | n=3 | n=4 |
|-----|-----|-----|-----|
| 0 | | | 0 000 |
| 1 | | | 0 001 |
| | | | 0 011 |
| | | | 0 010 |
| | 0 0 | | 0 110 |
| | 0 1 | | 0 111 |
| | 1 1 | | 0 101 |
| | 1 0 | | 0 100 |
| | | | 1 100 |
| | | | 1 101 |
| | | 0 00 | 1 111 |
| | | 0 01 | 1 110 |
| | | 0 11 | 1 010 |
| | | 0 10 | 1 011 |
| | | 1 10 | 1 001 |
| | | 1 11 | 1 000 |
| | | 1 01 | |
| | | 1 00 | |

- 构建 n 位格雷码的步骤
- 1. 对于 n = 1，格雷码仅为 {0, 1}；
- 2. 假设我们已获得 (n-1) 位代码；
- 3. 复制 (n-1) 位代码以获得两个副本；
- 4. 将 '0' 追加到第一个 (n-1) 位代码副本的左侧；
- 5. 反转第二个 (n-1) 位代码副本的顺序以获得反射；
- 6. 将 '1' 追加到反转后的 (n-1) 位代码的左侧；
- 7. 将两个 (n-1) 位代码副本追加以形成 n 位格雷码。

图 2.28. 从 (n-1) 位格雷码生成 n 位格雷码。

完整的格雷码生成函数和示例主程序如下：

```c
#include <stdio.h>
#include <stdlib.h> // malloc
#include <math.h> // double pow(double, double)
#define columns 8 // The example limits the size to 7 columns
#define rows 256 // 256 = pow(2, 8)
char **gcode(int n);
void main() {
    char *g; int i, n, p;
    printf("please enter an integer n for n-bit Gray code\n");
    scanf("%d", &n); // Note: 0 < n < columns
    g = gcode(n); // Call recursive gcode function
    p = (int) pow(2, n);
    for (i=0; i<p; i++) {
        printf("%s\n", g[i]); // Print each element in array
    }
}
```

```c
char **gcode(int n) {
    int i, j, p, q;
    char **sizem, **sizen; // pointers to 2-D arrays
    p = (int) pow(2, n); // The length of size-n-code
    q = (int) p/2; // create an array of pointers
    sizem = (char **) malloc(sizeof(char[rows]));
    for (i = 0; i<p; i++) {
        sizen[i] = (char *) malloc(sizeof(char[columns]));
    }
    if (n<=1) { // stopping condition
        sizen[0][0] = '0';
        sizen[0][1] = '1'; // add terminator
        sizen[1][0] = '1';
        sizen[1][1] = '0'; // add terminator
        return sizen;
    }
    else {
        sizem = gcode(n-1);
        for (i = 0; i < q; i++) {
            sizen[i][0] = '0';
            for (j = 1; j<=n; j++) {
                sizen[i][j] = sizem[i][j-1];
            }
        }
        for (i = 0; i < q; i++) {
            sizen[q+i][0] = '1';
            for (j = 1; j<=n; j++) {
                sizen[q+i][j] = sizem[q-i-1][j-1];
            }
        }
    }
    for (i = 0; i < q; i++)
        free(sizem[i]); // free each row
}
```

![](img/2d62ff58ee858b9744f03ead2bbceaf2_128_0.png)
