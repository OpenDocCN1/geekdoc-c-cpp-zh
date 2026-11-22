

```
Maze::GetMazeCellRowCol(Start, startNode->GridPos[0], startNode->GridPos[1]);
Maze::GetMazeCellRowCol(Target, targetNode->GridPos[0], targetNode->GridPos[1]);
```

上面的代码初始化了所需的数据结构，包括 OpenList（优先队列）、ClosedList（用于跟踪每个网格单元是否已被访问的二维布尔矩阵）以及用于路径生成的 StartNode 和 TargetNode。

在路径查找开始之前，以下代码初始化起始节点的 GCost 和 HCost，然后将 StartNode 添加到 OpenList（实现为优先队列）中：

```
//Set the start node's G value to be 0
startNode->GCost = 0;
//Calculate the H value
startNode->HCost = ManhattanDistance(startNode, targetNode);
OpenList.push(startNode); //Enqueue the start node

int directions[4][2] = {
    {-1, 0}, {0, 1}, {0, -1}, {1, 0}};
    //These four vectors help lead to the left,
    //right, down, and up adjacent neighbours
```

在这里，directions 数组定义了用于定位当前节点周围四个相邻单元的向量。

完成这些初始步骤后，路径查找过程可以在以下代码中开始：

```
while (!OpenList.empty())
{
    //Get the shortest found neighbour node
    Node* currentNode = OpenList.top();
    OpenList.pop();

    int row = currentNode->GridPos[0];
    int col = currentNode->GridPos[1];
    ClosedList[row][col] = true; //Mark as a visited node

    //If it reaches the target node, return the found path
    if (currentNode->GridPos[0] == targetNode->GridPos[0]
    && currentNode->GridPos[1] == targetNode->GridPos[1])
    {
        return ReconstructPath(currentNode);
    }
    //Visit the four neighbour nodes
    for (const auto& dir : directions)
    {
        int row = currentNode->GridPos[0] + dir[0];
        int col = currentNode->GridPos[1] + dir[1];
        //If the neighbour node is valid and has not been visited
        if (Maze::IsValidNode(row, col)
        && !ClosedList[row][col])
        {
            float newGCost = currentNode->GCost + 1;
            Vector3 pos = Maze::GetCellPosition(row, col);
            Node* neighborNode = new Node(pos, currentNode);
            neighborNode->GridPos[0] = row;
            neighborNode->GridPos[1] = col;
            neighborNode->GCost = newGCost;
            neighborNode->HCost =
                ManhattanDistance(neighborNode, targetNode);
            //Add the new visited node to the priority queue
            OpenList.push(neighborNode);
        }
    }
    return {};
}
```

上面的代码块执行路径查找过程。FindPath 函数将当前节点标记为已访问，然后遍历其相邻节点。对于每个相邻节点，它计算 GCost 和 HCost 并将节点添加到 OpenList。然后，总成本最低的节点从 OpenList 中弹出并设置为新的当前节点。此过程持续进行，直到目标节点成为当前节点。最后，调用 ReconstructPath 函数来返回找到的路径。

你现在已经探索了 A* 路径查找算法的核心原理，包括其运作方式以及它如何应用于基于网格的环境中的导航。这些概念为理解游戏中的路径查找奠定了坚实基础。作为下一步，建议你下载并探索 Demo9c 项目，以检查和跟踪源代码，这将进一步巩固你的理解，并提供关于算法在实际场景中实现方式的实用见解。

## 摘要

本章深入探讨了传统 AI 算法及其在游戏开发中的应用。它首先介绍了用于控制玩家角色动画的有限状态机（FSM），实现了行走和攻击动作的无缝过渡，如 Demo9a 项目所示。

第二部分侧重于行为树（BT），用于指导 NPC 的决策。NPC 可以守卫区域、追逐玩家，或在玩家进入特定范围时攻击。Demo9b 展示了将行为树（BT）与有限状态机（FSM）和导航运动技术相结合，将这些工具结合起来以管理决策、动画过渡和运动。

最后，本章介绍了 A* 路径查找算法。通过使用 Demo9c，你学习了如何生成基于网格的迷宫，应用 A* 算法来寻找最优路径，并使用优先队列作为开放列表来探索相邻节点。该演示还说明了如何沿着确定的路径从起点移动角色到目标点。

在下一章中，我们将深入探讨现代 AI 技术，探索机器学习和深度学习如何改变游戏开发。

## 10 游戏 AI 的机器学习算法

AI 的快速发展释放了巨大的潜力，并在各个行业开辟了新的可能性，游戏行业也不例外。AI 技术已从基于规则的基础系统发展到机器学习和深度学习等更复杂的方法，使开发者能够创建更具动态性、响应性和智能性的游戏环境。AI 在游戏中的应用已从传统的 NPC 行为转向更复杂的系统，这些系统可以适应玩家行为、预测策略，甚至生成内容。这种演变不仅增强了游戏的真实感和沉浸感，还引入了以前难以想象的新游戏机制。

**神经网络**可以被训练来模拟复杂的决策过程，而**深度学习算法**可以处理大量数据以改进游戏性和角色交互。游戏行业的趋势越来越倾向于使用这些 AI 模型来驱动 NPC、程序化内容生成，甚至游戏设计元素。因此，玩家现在可以体验到充满活力和反应性的游戏，这些游戏会不断适应他们的策略和行为。

本章深入探讨现代 AI 技术，重点介绍神经网络、影子学习和深度学习。通过神经网络的实际 C++ 实现代码，本章提供了这些技术的实际应用，涵盖以下主题：

- 回顾 AI 的发展历程
- 学习神经网络的基本概念
- 理解神经网络如何进行预测
- 理解神经网络如何学习
- Demo10：AI 控制的炮塔防御游戏

在本章结束时，你将牢固掌握如何在游戏中应用神经网络。这包括构建网络模型、生成训练数据、训练 AI 模型，以及在游戏中使用训练好的模型来控制 NPC。

## 技术要求

从 GitHub 下载 Knight Visual Studio 解决方案。以下是仓库链接：
https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms

本章的演示项目位于 Knight Visual Studio 解决方案中（https://github.com/PacktPublishing/Practical-C-Game-Programming-with-Data-Structures-and-Algorithms/tree/main/Knight），具体位于以下项目名称下：

| 项目名称 | 描述 |
|---|---|
| Demo10 | AI 控制的炮塔 |

表 10.1 - 本章使用的示例项目

该项目演示了本章涵盖概念的实现，是理解所讨论算法实际应用的关键。

## 回顾 AI 的发展历程

人工智能（AI）已从早期的基于规则的系统发展为塑造当今世界的强大技术。在 20 世纪中叶，AI 始于符号推理和专家系统——这些机器遵循人类定义的规则，在有限的上下文中模拟决策。

然而，这些早期系统受限于有限的计算能力和数据，仅适用于狭窄的专业任务。20 世纪 80 年代和 90 年代发生了一场重大转变，更快的处理器、增加的存储空间以及 GPU 的兴起使 AI 能够处理复杂的计算和大型数据集。

