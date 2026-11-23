

- H (氢)
- He (氦)
- Li (锂)
- Be (铍)
- B (硼)
- C (碳)

如果按所示顺序插入这些元素的化学符号（即这些元素在元素周期表中出现的顺序），会发生什么？第一次插入很容易，因为树最初是空的。包含符号 `H` 的节点成为树的根节点。如果在符号 `He` 上调用 `insertNode`，新节点将添加到包含 `H` 的节点之后，因为 `He` 在字典序中位于 `H` 之后。因此，树中的前两个节点排列如下：

![](img/0b1a45d6f24e03accf8c3b950de16661_710_0.png)

为了跟踪树是否平衡，AVL 算法为每个节点关联一个整数，它只是右子树的高度减去左子树的高度。这个值称为节点的 **平衡因子**。在包含前两个元素符号的简单树中，这里显示在每个节点右上角的平衡因子如下：

![](img/0b1a45d6f24e03accf8c3b950de16661_710_1.png)

到目前为止，树是平衡的，因为没有节点的平衡因子绝对值大于 1。然而，当你添加下一个元素时，情况会发生变化。如果遵循标准插入算法，添加 `Li` 会导致以下配置：

![](img/0b1a45d6f24e03accf8c3b950de16661_710_2.png)

在这里，根节点失去平衡，因为其右子树高度为 2，左子树高度为 0，两者相差超过 1。

要修复不平衡，你需要重构树。对于这组节点，只有一种平衡配置，其中节点相互之间按正确顺序排列。该树以 He 为根节点，H 和 Li 分别位于左子树和右子树中，如下所示：

![](img/0b1a45d6f24e03accf8c3b950de16661_711_0.png)

这棵树再次平衡了，但一个重要问题仍然存在：你如何知道要执行什么操作才能恢复树的平衡？

## 单旋转

AVL 策略背后的基本洞察是，你可以通过简单重新排列节点来始终恢复树的平衡。如果你思考纠正前面示例中不平衡所需的步骤，很明显 He 节点向上移动成为根节点，而 H 节点向下移动成为其子节点。在某种程度上，这种变换具有将 H 和 He 节点向左旋转一个位置的特征，如下所示：

![](img/0b1a45d6f24e03accf8c3b950de16661_711_1.png)

参与旋转操作的两个节点称为旋转轴。在由 H、He 和 Li 元素组成的示例中，旋转是围绕 H-He 轴执行的。因为此操作将节点向左移动，所以该图示的操作称为左旋转。如果树在相反方向上失去平衡，你可以应用一种称为右旋转的对称操作，其中所有操作都只是反转。例如，接下来两个元素——Be 和 B——的符号各自被添加到树的左边缘。为了重新平衡树，你必须围绕 Be-He 轴执行右旋转，如下图所示：

![](img/0b1a45d6f24e03accf8c3b950de16661_712_0.png)

不幸的是，简单的旋转操作并不总能恢复树的平衡。例如，考虑当你向树中添加 C 时会发生什么。在执行任何平衡操作之前，树看起来像这样：

![](img/0b1a45d6f24e03accf8c3b950de16661_712_1.png)

树根处的 He 节点失去平衡。如果你尝试通过围绕 Be-He 轴向右旋转树来纠正不平衡，你会得到以下树：

![](img/0b1a45d6f24e03accf8c3b950de16661_712_2.png)

旋转后，树和之前一样不平衡。唯一的区别是，根节点现在在相反方向上失去平衡。

## 双旋转

最后这个示例中的问题源于参与旋转的节点具有异号的平衡因子。当出现这种情况时，单次旋转不够。要修复问题，你需要进行两次旋转。在旋转失去平衡的节点之前，你先向相反方向旋转其子节点。旋转子节点使父节点和子节点中的平衡因子具有相同的符号，这意味着第二次旋转将成功。这一对操作称为 *双旋转*。

为了说明双旋转操作，请考虑添加符号 C 后的前面不平衡的元素树。第一步是围绕 Be-H 轴向左旋转树，如下所示：

![](img/0b1a45d6f24e03accf8c3b950de16661_713_0.png)

得到的树在根节点处仍然不平衡，但 H 和 He 节点现在具有相同符号的平衡因子。在这种配置下，围绕 H-He 轴向右进行单次旋转将恢复树的平衡，如下所示：

![](img/0b1a45d6f24e03accf8c3b950de16661_713_1.png)

在描述这些树的论文中，Adelson-Velskii 和 Landis 展示了他们树平衡算法的以下属性：

- 如果向 AVL 树中插入新节点，你可以通过执行最多一次操作（单旋转或双旋转）来始终恢复其平衡。

- 完成旋转操作后，旋转轴处的子树高度始终与插入新节点之前相同。此属性确保树中更高层级的任何平衡因子都不会改变。

## 实现 AVL 算法

虽然该过程涉及相当多的细节，但为 AVL 树实现 `insertNode` 并不像你想象的那么困难。你需要做的第一个更改是在节点结构中包含一个新字段，以便跟踪平衡因子，如下所示：

```
struct BSTNode {
 string key;
 BSTNode *left, *right;
 int bf;
 };
```

`insertNode` 本身的代码出现在图 16-6 中。如你从代码中所见，`insertNode` 是作为对函数 `insertAVL` 的包装器实现的，乍看之下似乎具有相同的原型。两个函数的参数确实相同。唯一的区别是，`insertAVL` 返回一个整数值，表示插入节点后树高度的变化。这个返回值始终为 0 或 1，使得代码在递归调用的层级之间返回时，很容易修复树的结构。简单情况是

- 用新节点替换 `NULL` 树，这会使高度增加 1

- 在现有节点中遇到键，这会使高度保持不变

在递归情况中，代码首先将新节点添加到相应的子树，并在局部变量 `delta` 中跟踪高度的变化。如果插入所在的子树高度未发生变化，则当前节点中的平衡因子也必须保持不变。但是，如果子树高度增加了，则有三种可能性：

- 该子树之前比该节点中的另一子树更短。在这种情况下，插入新节点实际上使树比之前更平衡。当前节点的平衡因子变为 0，根植于该处的子树高度保持与之前相同。

## 图 16-6 向 AVL 树插入节点的代码

```
/* Function: insertNode
 * Usage: insertNode(t, key);
 *
 * Inserts a node with the specified key into the correct position in the
 * binary search tree. If key already exists in the tree, this call has
 * no effect.
 */
void insertNode(BSTNode * & t, string key) {
   insertAVL(t, key);
}

/* Function: insertAVL
 * Usage: delta = insertAVL(t, key);
 *
 * Enters the key into the tree whose is passed by reference as the first
 * argument. The return value is the change in depth in the tree, which
 * is used to correct the balance factors in ancestor nodes.
 */
int insertAVL(BSTNode * & t, string key) {
   if (t == NULL) {
      t = new BSTNode;
      t->key = key;
      t->bf = 0;
      t->left = t->right = NULL;
      return 1;
   }
   if (key == t->key) return 0;
   if (key < t->key) {
      int delta = insertAVL(t->left, key);
      if (delta == 0) return 0;
      switch (t->bf) {
         case +1: t->bf = 0; return 0;
         case 0: t->bf = -1; return +1;
         case -1: fixLeftImbalance(t); return 0;
      }
   } else {
      int delta = insertAVL(t->right, key);
      if (delta == 0) return 0;
      switch (t->bf) {
         case -1: t->bf = 0; return 0;
         case 0: t->bf = +1; return +1;
         case +1: fixRightImbalance(t); return 0;
      }
   }
}

