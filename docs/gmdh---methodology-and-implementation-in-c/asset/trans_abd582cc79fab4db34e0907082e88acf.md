
在某些情况下，移动智能体（阶段II和III）可以用于更好地探索搜索空间并搬运所选对象。

阶段4：自然选择。将对象留在对其条件最佳的单元中。每个智能体可以在多个位置留下对象的一个实例（副本）。因此，在搬运之后，每个对象可能位于多个单元中，此时需要进行选择：每个对象必须只保留在一个单元中。

因此，每个对象保留在条件最佳的单元中：

$(g, w) = \arg\min_{l,p} D(C^{l,p}, o_r) \cdot (1 - D_n(C^{l,p}, o_r)), \quad \forall l, p = \overline{1, m}$

其中$(g, w)$是对于智能体$r$的对象$o_r$条件最佳的单元。

阶段5：单元中对象的合并。在执行阶段2-4若干次后，对单元中的对象进行合并，这对于在聚类中更好地聚合对象是必要的。每个单元中的所有对象合并为一个新对象。新对象的坐标等于单元中基础对象中心的坐标：

$x_i^{(l,p)} = \frac{1}{N(l,p)} \sum_{o \in O^{(l,p)}} x_i^{(l,p)}, \quad \forall i = \overline{1, n},$

其中$O^{(l,p)}$是单元$(l,p)$中对象的集合，$N^{(l,p)}$是单元$(l,p)$中对象的数量，$n$是特征数量，$x_i^{(l,p)}$是单元$(l,p)$中新的合并对象的坐标。在后续迭代中，智能体处理新的合并对象。

## 8.4 多智能体聚类的计算机代码

所提出的多智能体聚类方法的代码已详细给出（参见随附光盘中第8章的目录）。

该项目由以下文件组成：

- `beesClustering.m` — 是主模块，它利用其他模块的函数，基于蜜蜂行为建模实现多智能体聚类。
- `beesMoving.m` — 实现查找对象并将其搬运到其他单元的模块。
- `beesTraveling.m` — 实现智能体在搜索空间中移动，目的是将搬运的对象留在具有相似对象的单元中。
- `calcDistance.m` — 实现两点之间欧几里得距离及其他一些参数的计算。
- `correct.m` — 定义最终聚类、它们的中心以及所获得聚类的对象。
- `correctSystem.m` — 实现将相似对象合并为新对象，并保存输入数据集中基础对象索引的信息。
- `getCondFor.m` — 用于计算搜索空间中某个指定单元内某对象条件的函数。
- `getWorst.m` — 获取单元中条件最差的对象。
- `initBees.m` — 在每次迭代时初始化方法。
- `myNaturalSelection.m` — 实现自然选择：将对象留在对其条件最佳的单元中。
- `readme.txt` — 说明文件。
- `sample.mat` — 包含合成数据测试样本的MATLAB文件。

在接下来的小节中，给出了使用MATLAB实现所提出的多智能体聚类方法主要步骤的程序概述。

### 8.4.1 智能体的移动

智能体的移动（第8.3节中的阶段2和3）在以下函数中实现：beesMoving.m（阶段2）和beesTraveling.m（阶段3）。

在beesMoving.m的开始，定义了函数beesMoving（第1行）。该函数的参数如下：inNaturalSystem是单元的基础矩阵；inBees是智能体数组及其相关信息；sample是对象样本（包含每个对象特征值的信息）；idxHaveObjects是包含某些对象的单元坐标信息数组（假设蜜蜂相互交换关于含对象源的信息，因此在建模中智能体知道哪些单元有对象）。最终，该函数返回更新后的单元信息矩阵outNaturalSystem和更新后的智能体数组outBees。

每个智能体i的移动循环开始（第3行）。

```
1. function [outNaturalSystem, outBees] = beesMoving(inNaturalSystem, inBees, sample, idxHaveObjects)
2.
3. for i=1:size(inBees,2)
```

在第一个循环中，定义智能体没有要搬运的对象（第4行）；然后随机选择单元（第5–7行）。

```
4.     inBees(i).has = -1;
5.     idxTN = round(rand(1,1)*(size(idxHaveObjects,2)-1))+1;
6.     tN(1) = idxHaveObjects(idxTN).x;
7.     tN(2) = idxHaveObjects(idxTN).y;
```

如果所选单元的坐标正确（第8行），则执行第8.3节所述阶段2的所有情况：如果单元中有一个对象，则执行第10-15行；如果单元中有两个对象（第16-21行）；如果单元中有两个以上对象，则执行第22-30行。这些情况的实现简单易懂。在第三种情况下，使用了函数`getWorst`。下面将对这个函数进行说明。

```
8.     if (length(find(tN>0))==2) & (length(find(tN<=size(inNaturalSystem,2)))==2)
9.         %check the position tN
10.        if (inNaturalSystem(tN(1), tN(2)).cnt==2) & (rand(1,1)>0.5)
11.            fprintf('\n Bee jumps up when 2 in current\n');
12.            inNaturalSystem(tN(1), tN(2)).objects(round(1+(rand(1,1)*(length(inNaturalSystem(tN(1), tN(2)).objects)-1))));
13.            inNaturalSystem(tN(1), tN(2)).objects(round(1+(rand(1,1)*(length(inNaturalSystem(tN(1), tN(2)).objects)-1))));
14.            inBees(i).x = tN(1);
15.            inBees(i).y = tN(2);
16.        elseif (inNaturalSystem(tN(1), tN(2)).cnt==1) & (rand(1,1)>0.5)
17.            fprintf('\n Bee picks up when 1 in current\n');
18.            inBees(i).has = inNaturalSystem(tN(1), tN(2)).objects(1);
19.            inBees(i).x = tN(1);
20.            inBees(i).x = tN(1);
21.            inBees(i).y = tN(2);
22.        elseif inNaturalSystem(tN(1), tN(2)).cnt > 2
23.            fprintf('\n Bee picks up when more than 2 in current\n');
24.            mat2str(inNaturalSystem(tN(1), tN(2)).objects);
25.            fprintf('\n%s\n', mat2str(sample(inNaturalSystem(tN(1), tN(2)).objects)));
26.            inBees(i).has = inNaturalSystem(tN(1), tN(2)).objects(getWorst(inNaturalSystem(tN(1), tN(2)).objects, sample));
27.            fprintf(' Bee chosen: %s\n', mat2str(sample(inBees(i).has)));
28.            inBees(i).src = tN;
29.            inBees(i).x = tN(1);
30.            inBees(i).y = tN(2);
31.        end;
32.    end;
33. end;
34. end;
35.
36. outNaturalSystem = inNaturalSystem;
37. outBees = inBees;
```

最后，返回结果（第36、37行）。

按照惯例，在模块beesTraveling.m中，定义了起始函数beesTraveling（第1行）。该函数的输入和输出参数与前面描述的beesMoving函数的参数类似。

每个智能体的移动循环开始（第3行）。如果智能体有要搬运的对象（第4行），则它会尝试为搬运的对象找到一个冗余单元（第5-42行）。

首先，在含有对象的单元中随机选择一个单元（第5-7行）。然后，检查所选单元（第8行），并检查所选单元中没有与智能体搬运的对象类似的对象（第11行）。然后执行第8.3节所述的情况。

```
1. function [outNaturalSystem, outBees] = beesTraveling(inNaturalSystem, inBees, sample, idxHaveObjects)
2.
3. for i=1:size(inBees,2)
4.     if (inBees(i).has ~= -1)
5.         idxTN = round(rand(1,1)*(size(idxHaveObjects,2)-1))+1;
6.         tN(1,1) = idxHaveObjects(idxTN).x;
7.         tN(1,2) = idxHaveObjects(idxTN).y;
8.         if ((length(find(tN>0))==2) & (length(find(tN<=size(inNaturalSystem,2)))==2))
9.             fprintf('\n current Pos: (%d, %d) and has =%s: current agent has =%d \n', tN(1,1), tN(1,2), mat2str(inNaturalSystem(tN(1,1), tN(1,2)).objects), inBees(i).has);
10.            %check the position tN
11.            if ((isempty(find(inNaturalSystem(tN(1,1), tN(1,2)).objects==inBees(i).has))))
```

情况1（第12行）在第13-17行中实现：

```
12.                if (rand(1,1)>0.5) & (inNaturalSystem(tN(1), tN(2)).cnt ==1)
13.                    fprintf('\n_ one in dst____\n');
14.                    inBees(i).x = tN(1);
15.                    inBees(i).y = tN(2);
16.                    inNaturalSystem(tN(1,1), tN(1,2)).objects = [inNaturalSystem(tN(1,1), tN(1,2)).objects, inBees(i).has];
17.                    inNaturalSystem(tN(1,1), tN(1,2)).cnt = inNaturalSystem(tN(1,1), tN(1,2)).cnt + 1;
```

然后，如果情况1未执行，则检查情况2的条件（第18行）。在此基础上，计算搬运对象的条件（第20、21行）以及所选单元中对象的信息（第22行），
