

![](img/b600ed831cda07dfedb629b85747f559_402_0.png)

图 12.5 生成三个元素所有子集的算法的另一种二叉递归树。

使用调试器，无论是否包含第 17 行，以便检查部分解的演变。

最后，对 `generate_subsets_wrapper(['a', 'b', 'c'])` 的调用会产生以下输出：

```
{
{c}
{b}
{b, c}
{a}
{a, c}
{a, b}
{a, b, c}
}
```

### 12.2.1.2 可变长度的部分解

在之前的算法中，部分解的长度始终相同（n）。因此，该过程可以用于大小不变的列表或数组。在这种情况下，参数 i 用于指定要添加到部分解中的元素的索引。相反，另一种可能性是使用可变大小的部分解，此时不再需要 i。图 12.5 显示了另一棵递归树，其结构与图 12.4 中的相同，但节点旁边的标签指定了每次方法调用中的部分解，其中每个元素都有意义。

### 清单 12.2 打印列表中所有元素子集的替代代码

```
def generate_subsets_alt(sol, a):
    # Base case
    if len(sol) == len(a):
        # Print complete solution
        print_subset_binary(sol, a)
    else:
        # Generate candidate elements
        for k in range(0, 2):
            # Include candidate in partial solution
            sol = sol + [k]
            # Expand partial solution at position i+1
            generate_subsets_alt(sol, a)
            # Remove candidate from partial solution
            del sol[-1]

def generate_subsets_alt_wrapper(elements):
    sol = []
    generate_subsets_alt(sol, elements)
```

清单 12.2 展示了一种符合此方法的方法，与清单 12.1 中的代码非常相似。首先，如果解包含 n 个元素，它会打印该解（基本情况）。在递归情况下，它使用相同的循环，在部分解末尾追加 0 或 1，随后调用自身。在此例中，第 17 行的代码是必要的，方法在递归调用自身之前必须“撤销”对部分解的更改。与清单 12.1 中的算法在合并 1 时覆盖部分解中的 0 不同，在此例中，方法需要从列表中删除 0，以便正确合并 1。因此，调用递归方法意味着向部分解添加一个元素（第 14 行），算法在从递归调用返回后将其删除（第 17 行）。清单 12.1 第 17 行的代码起着类似的作用，但在该方法中并非必需。关于效率，动态向数据结构追加和删除元素可能很耗时。因此，为部分解分配固定内存并不改变其大小地更新它通常更高效。就此而言，清单 12.1 中的代码运行速度比 generate_subsets_alt 方法更快。最后，对于这种替代算法，包装器方法必须将部分解初始化为空列表。

![](img/b600ed831cda07dfedb629b85747f559_404_0.png)

图 12.6 生成三个元素所有排列的算法的递归树。

## 12.2.2 排列

本节考察两种相似的算法，用于打印给定列表中 n 个不同元素的所有可能排列。表示排列的一种方式是通过 0 到 n - 1 的索引列表，这些索引引用输入列表中元素的位置。例如，给定列表 [a, b, c]，部分解 [1, 2, 0] 将表示排列 [b, c, a]。然而，以下算法将简单地使用由输入列表的项目（以及 None 值）组成的部分解。图 12.6 显示了针对列表 [a, b, c] 的它们递归树的结构。请注意，部分解的长度为 n，但只有前几个项目有意义。在首次调用方法时，部分解是“空”的，其中所有元素均设置为 None。这些过程还接收一个参数 i，初始设置为 0，用于指定已包含在部分解中的候选元素数量。因此，它指示方法在部分解中引入新候选元素的位置，这也等同于递归树中与方法调用相关的节点的深度。

这些方法首先将输入列表的 $n$ 个候选元素之一引入部分解的第一个位置。由于有 $n$ 种可能性，根节点有 $n$ 个子节点。在树的下一层，方法调用自身 $n - 1$ 次，因为出现在第一个位置的元素不能在排列中再次出现。同样，在下一层，部分解包含两个元素，方法调用自身 $n - 2$ 次。通常重复此过程，直到到达基本情况，即递归树的叶子节点，此时部分解是完整的排列。

下一小节将描述这两种方法，它们之间的主要区别在于如何测试部分解的有效性。

### 12.2.2.1 不使用额外数据结构的部分解有效性

清单 12.3 显示了一个符合图 12.6 递归树的第一种方法。由于 `i` 指示部分解 `sol` 中的元素数量，第一个 `if` 语句检查方法是否已到达基本情况。如果结果为 `True`，该过程只需打印存储在 `sol` 中的排列。如果算法未到达基本情况，它使用循环来尝试将初始输入列表 `elements` 中的每个候选项目包含在部分解中。循环计数器 `k`（作为 `elements` 的索引）因此接收 0 到 $n - 1$ 的值。随后，算法测试第 `k` 个候选项是否已包含在部分解中（第 10 行）。需要注意的是，尽管该语句可以写成一行，但在最坏情况下需要检查 `i` 个值。如果第 `k` 个候选项不在部分解中，方法将其包含进去（第 13 行），并在第 16 行执行递归调用，递增 `i` 的值。最后，方法在执行递归调用后不需要“撤销”第 19 行的赋值，因为它只是覆盖 `sol[i]` 的值。换句话说，递归调用后不需要将 `sol[i]` 重置为 `None`。尽管如此，代码仍包含该指令，以便其递归树与图 12.6 所示的完全一致。

方法 `generate_permutations_wrapper` 是一个包装器过程，用于用 $n$ 个 `None` 值初始化部分解，并以 `i` 设置为 0 调用 `generate_permutations`。最后，代码包含一个基本过程，用于打印列表，其元素之间用空格字符分隔。

### 清单 12.3 打印列表中所有元素排列的代码

```
def generate_permutations(i, sol, elements):
    # Base case
    if i == len(elements):
        print_permutation(sol) # complete solution
    else:
        # Generate candidate elements
        for k in range(0, len(elements)):
            # Check candidate validity
            if not elements[k] in sol[0:i]:
                # Include candidate in partial solution
                sol[i] = elements[k]
                # Expand partial solution at position i+1
                generate_permutations(i + 1, sol, elements)
                # Remove candidate from partial solution
                sol[i] = None # not necessary

def generate_permutations_wrapper(elements):
    sol = [None] * (len(elements))
    generate_permutations(0, sol, elements)

def print_permutation(sol):
    for i in range(0, len(sol)):
        print(sol[i], '', end='')
    print()
```

最后，与本章包含的其他算法类似，该方法使用循环来考虑将每个可能的候选项包含在部分解中。如果不考虑内部节点中的约束，生成的算法将导致一棵完全的 n 叉递归树（每个内部节点将有 n 个子节点），该树将包含 n^n 个叶子节点。当然，我们可以测试这些 n^n 个叶子节点处的部分解是否有效。然而，在内部节点中检查候选项的有效性，并在算法检测到部分解永远无效时立即丢弃不必要的递归调用，效率要高得多。因此，在第 6 行，条件验证候选项是

