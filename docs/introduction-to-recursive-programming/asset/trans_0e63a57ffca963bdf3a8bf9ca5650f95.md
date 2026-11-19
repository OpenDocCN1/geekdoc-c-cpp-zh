

包含这两个额外参数以存储这些数量是高效的。特别是，w_left 存储剩余容量，而 current_v 保存对象值的总和。其优势在于它们可以在单个步骤中更新。

此外，该方法在执行过程中需要存储找到的最佳解。参数 opt_sol 存储此信息，当到达递归树的叶节点时，它将是部分解的副本。最后，opt_v 包含与 opt_sol 关联的最优值总和。此参数在某种意义上也是冗余的，因为给定 opt_sol 可以计算其值。但是，将此信息作为参数传递更高效。

通常，递归函数首先分析基本情况。如果该方法已完成一个部分解（第 4 行），它会检查部分解的当前值是否大于之前任何步骤中找到的最佳值（第 6 行）。如果结果为 True，它会更新 opt_v，并用 sol 中的值覆盖 opt_sol 的值。该方法稍后将在第 31 行返回 opt_v。执行该方法后，列表 opt_sol 的值将可用，因为它是一个可变对象。

在递归情况下，该方法生成要包含在二进制部分解列表中的候选项（零或一个），在第 13 行。然后它使用条件 k*w[i] <= w_left 来检查是否可以剪枝递归树。一方面，如果 k = 0，则对象不会被放入背包，且条件始终为 True，因为 w_left 是非负数。但是，如果 k = 1，算法只有在对象能放入时才能将其放入背包。换句话说，w_i 必须小于或等于背包的剩余容量。该方法将继续通过更新部分解、背包剩余容量以及背包中对象值的总和来进行。函数使用这些新参数执行递归调用，将结果存储在 opt_v 中，最终在第 31 行返回。

关于包装函数，i 初始为 0，w_left 存储总容量 C，而 current_v 为 0，因为背包是空的。最优值 opt_v 可以是 0 或某个负数。在图 12.15 中，我们假设它是负数。这仅意味着该方法即使在最优解为空集时（即最左侧叶节点）也会更新最优解。

最后，清单 12.13 显示了一段简单的迭代代码，可用于打印问题的解。其最优值可以从部分解和值列表中计算得出。但是，该方法将此类值作为参数包含在内，因为函数 knapsack_0_1

### 清单 12.13 与 0-1 背包问题相关的辅助代码。

```
def print_knapsack_solution(sol, w, v, C, opt_value):
    n = len(sol)
    k = 0
    while k < n and sol[k] == 0:
        k = k + 1
    total_weight = 0
    if k < n:
        print('(', w[k], ',', v[k], ')', sep='', end='')
        total_weight = total_weight + w[k]
    for i in range(k + 1, n):
        if sol[i] == 1:
            total_weight = total_weight + w[i]
            print(' + ', sep='', end='')
            print('(', w[i], ',', v[i], ')', sep='', end='')
    print(' => ', '(', total_weight,
          ',', opt_value, ')', sep='')
w = [3, 6, 9, 5] # List of object weights
v = [7, 2, 10, 4] # List of object values
C = 15 # Weight capacity of the knapsack
knapsack_0_1_wrapper(w, v, C)
```

并返回它，因此在 knapsack_0_1_wrapper 中可直接使用。最后几行仅定义问题的一个实例并计算其解。

## 12.7.2 分支定界算法

分支定界可以被视为回溯法的一种变体，用于对离散和组合优化问题的解进行更高效的穷尽搜索。其思想是使用边界来剪枝递归树，不仅在部分解不满足问题约束时进行剪枝，而且在确定扩展部分解不会产生比之前步骤中找到的最佳解更好的解时也进行剪枝。

我们将针对 0-1 背包问题考察的分支定界算法的关键在于使用一个额外参数来存储通过扩展部分解可能获得的最大值总和。如果在某个方法调用中，该值小于算法在之前步骤中找到的最佳值，则不会继续扩展部分解，因为它无法获得更好的解。这使我们能够在更多节点处剪枝递归树，从而实现显著更高效的搜索。

图 12.16 说明了与图 12.15 中相同的权重、值和背包容量的递归树。在此情况下，节点内的数字表示部分值，以及通过扩展相关部分解可能获得的最大可能值的边界，如 (a) 所示。最初，部分值为 0，边界是所有对象值的总和（即，23 = 7 + 2 + 10 + 4），如 (b) 所示，因为起初我们必须考虑每个对象都能放入背包的情况。

深度为 i 的每个内部节点可以有两个子节点。通过左分支下降意味着不将对象 i 放入背包。因此，部分值不变，但边界减少 vi，因为该对象不会将其值贡献给完整解的总和。相反，通过右分支下降时将对象放入背包。这意味着将 vi 加到部分值上，但边界保持不变。

与图 12.15 中的示例类似，该方法在阴影叶节点中更新迄今找到的最佳解。此外，用点状轮廓绘制的节点表示未执行的方法调用，因为对象重量之和超过了背包容量。此外，图中显示了一种带有较浅虚线轮廓的新类型节点。算法也会丢弃与这些节点关联的方法调用，因为边界值小于之前遇到的最佳值总和。例如，到达第四个叶节点后的最佳值为 14。之后，考虑到达部分值为 2 且边界为 16 的节点。舍弃第三个对象意味着将边界减少 10。这意味着通过扩展部分解可能获得的最大值总和为 16 – 10 = 6。由于 6 < 14（在节点下方描绘），算法避免调用该方法，从而剪枝递归树。请注意，它与图 12.15 中的递归树具有相同的结构，但包含的节点更少，因为它在更多情况下剪枝了树。在实践中，这一改进对效率可能产生显著影响。

清单 12.14 显示了解决该问题的分支定界代码，与清单 12.12 中的代码非常相似。它们之间的主要区别在于新的（第四个）参数 max_v，它存储边界。

x = 部分值
y = 最大可能值的边界

-v_i（不包含对象 i）

+v_i（包含对象 i）

x
y - v_i

x + v_i
y

(a)

w = [3, 6, 9, 5]
v = [7, 2, 10, 4]
C = 15

![](img/b600ed831cda07dfedb629b85747f559_435_0.png)

最优解：[1, 0, 1, 0]

(b)

图 12.16 0-1 背包问题分支定界算法的递归树。

### 清单 12.14 求解 0-1 背包问题的分支定界代码。

```
def knapsack_0_1_bnb(i, w_left, current_v, max_v, sol,
            opt_sol, opt_v, w, v, C):
    # Check base case
    if i == len(sol):
        # Check if better solution has been found
        if current_v > opt_v:
            # Update optimal value and solution
            opt_v = current_v
            for k in range(0, len(sol)):
                opt_sol[k] = sol[k]
    else:
        # Generate candidates
        for k in range(0, 2):
            # Check if recursion tree can be pruned
            # according to (capacity) constraint
            if k * w[i] <= w_left:
                # Update maximum possible value
                new_max_v = max_v - (1 - k) * v[i]
                # Check if recursion tree can be pruned
                # according to optimal value
                if new_max_v > opt_v:
                    # Expand partial solution
                    sol[i] = k
                    # Update remaining capacity
                    new_w_left = w_left - k * w[i]
                    new_current_v = current_v + k * v[i]
                    # Try to expand partial solution
                    opt_v = knapsack_0_1_bnb(i + 1, new_w_left,
                        new_current_v,
                        new_max_v, sol,
                        opt_sol, opt_v,
                        w, v, C)
    # return value of optimal solution found so far
    return opt_v

