

- 15. 编写一个程序，创建三个相同的数组 list1、list2 和 list3，每个包含 5000 个元素。程序随后使用冒泡排序对 list1 进行排序，使用选择排序对 list2 进行排序，使用插入排序对 list3 进行排序，并输出每个排序算法进行的比较次数和元素赋值次数。

- 16. 编写一个程序，创建三个相同的列表 list1、list2 和 list3，每个包含 5000 个元素。程序随后使用快速排序对 list1 进行排序，使用插入排序对 list2 进行排序，使用归并排序对 list3 进行排序，并输出快速排序和插入排序进行的比较次数和元素赋值次数，以及归并排序进行的比较次数。

- 17. 编写一个程序来测试你在第 26 练习中设计的函数。

- 18. 编写“选举结果”编程示例中函数 printResults 的定义。此外，编写一个程序，生成该编程示例示例运行中显示的输出。

- 19. 在“选举结果”编程示例中，类 candidateType 包含一个名为 calculateTotalVotes 的函数，用于计算候选人获得的总票数。处理投票数据后，该函数计算候选人的总票数。类 candidateType 的函数 updateVotesByRegion 仅更新特定地区的票数。修改该函数的定义，使其同时更新候选人获得的总票数。这样一来，主程序中的函数 addVotes 就不再需要了。使用修改后的函数 updateVotesByRegion 定义来修改并运行你的程序。

- 20. 在“选举结果”编程示例中，声明了类型为 unorderedArrayListType 的对象 candidateList 来处理投票数据。插入候选人数据以及更新和检索票数的操作有些复杂。成员变量 list 是 candidateList 的受保护成员，list 的每个组件都是私有成员。要更新候选人的票数，需要从 candidateList 中复制每个候选人的数据到类型为 candidateType 的临时对象，更新该临时对象，然后用临时对象替换候选人的数据。在本练习中，你需要修改“选举结果”编程示例，以简化对候选人数据的访问。按如下方式从类 unorderedArrayListType 派生类 candidateListType：

```cpp
class candidateListType:
    public unorderedArrayListType<candidateType>
{
    public:
    candidateListType(int size = 0);
    //constructor
    void processVotes(string fName, string lName, int region,
    //Function to update the number of votes for
    //a particular candidate for a particular region.
    //The name of the candidate, the region number, and
    //the number of votes are passed as parameters.
    void addVotes();
    //Function to find the total number of votes
    //received by each candidate.
    void printResult();
    //Function to output the voting data.
};
```

由于类 candidateListType 从类 unorderedArrayListType 派生，而 list 是类 unorderedArrayListType（继承自类 arrayListType）的受保护成员，因此 list 可以直接被类 candidateListType 的成员访问。

编写类 candidateListType 成员函数的定义。使用类 candidateListType 重写并运行你的程序。

![](img/aa84ba351d82a9d82a66bc1df372151c_1397_0.png)

## 二叉树

在本章中，你将学习：

- 1. 了解二叉树
- 2. 了解二叉树中使用的基本术语：左子树和右子树、路径、高度、节点的层、叶子、节点的父节点
- 3. 探索各种二叉树遍历算法
- 4. 探索如何实现二叉树上的基本操作
- 5. 了解二叉搜索树
- 6. 了解如何在二叉搜索树中组织数据
- 7. 了解如何在二叉搜索树中插入和删除元素
- 8. 探索非递归二叉树遍历算法
- 9. 探索作为参数的二叉树遍历算法和函数

在组织数据时，程序员的首要任务是以一种使元素插入、删除和查找（搜索）都能快速进行的方式来组织数据。你已经了解了如何在数组中存储和处理数据。由于数组是一种随机访问数据结构，如果数据组织得当（例如已排序），那么我们可以使用二分查找等搜索算法，从列表中有效地查找和检索元素。然而，我们知道在数组中存储数据有其局限性。例如，元素插入（尤其是当数组已排序时）和元素删除可能非常耗时，尤其是当列表大小非常大时，因为这些操作中的每一个都需要数据移动。为了加快元素插入和删除，我们使用了链表。链表中的元素插入和删除不需要任何数据移动；我们只需调整列表中的一些链接即可。然而，链表的一个缺点是必须按顺序处理。也就是说，要插入或删除元素，或者仅仅是搜索列表中的特定元素，我们必须从列表的第一个节点开始搜索。如你所知，顺序搜索仅适用于非常小的列表，因为顺序搜索的平均搜索长度是列表大小的一半。

### 二叉树

本章讨论如何动态组织数据，使元素插入、删除和查找更加高效。

我们首先介绍一些定义，以便于我们的讨论。

**定义：** 二叉树 T 要么为空，要么满足以下条件：

- i. T 有一个称为**根节点**的特殊节点；
- ii. T 有两个节点集合 LT 和 RT，分别称为 T 的**左子树**和**右子树**；以及
- iii. LT 和 RT 是二叉树。

假设 T 是一个根节点为 A 的二叉树。令 L_A 表示 A 的左子树，R_A 表示 A 的右子树。现在 L_A 和 R_A 都是二叉树。假设 B 是 L_A 的根节点，C 是 R_A 的根节点。B 称为 A 的**左孩子**；C 称为 A 的**右孩子**。此外，A 称为 B 和 C 的**父节点**。

二叉树可以以图形方式表示。在二叉树图中，二叉树的每个节点都表示为一个圆圈，圆圈由节点标记。二叉树的根节点绘制在顶部。根节点的左孩子（如果有）绘制在根节点下方和左侧。同样，根节点的右孩子（如果有）绘制在根节点下方和右侧。孩子通过从父节点指向子节点的箭头与父节点相连。箭头通常称为**有向边**或**有向分支**（或简称为**分支**）（参见图 19-1）。由于 L_A 的根节点 B 已经绘制，我们应用相同的（递归）过程来绘制 L_A 的其余部分。R_A 的绘制方式类似。如果一个节点没有左孩子，例如，我们从该节点向左画一条箭头，末端有三条堆叠的线。也就是说，箭头末端的三条线表示子树为空。

![](img/aa84ba351d82a9d82a66bc1df372151c_1399_0.png)

图 19-1 二叉树

在图 19-1 中，这棵二叉树的根节点是 A。根节点的左子树（我们用 $L_A$ 表示）是集合 $L_A = \{B, D, E, G\}$，根节点的右子树（我们用 $R_A$ 表示）是集合 $R_A = \{C, F, H\}$。$A$ 的左子树的根节点——即 $L_A$ 的根节点——是节点 $B$。$R_A$ 的根节点是 $C$，以此类推。显然，$L_A$ 和 $R_A$ 是二叉树。因为箭头末端的三条线表示子树为空，所以 $D$ 的左子树为空。另外，请注意，对于节点 $F$，其左孩子是 $H$，且节点 $F$ 没有右孩子。

示例 19-1 展示了非空二叉树。

### 示例 19-1

图 19-2 展示了包含一个、两个或三个节点的二叉树。

![](img/aa84ba351d82a9d82a66bc1df372151c_1399_1.png)

图 19-2 包含一个、两个或三个节点的二叉树

在图 19-2(a) 的二叉树中，根节点是 a，$L_A$ = 空，$R_A$ = 空。

