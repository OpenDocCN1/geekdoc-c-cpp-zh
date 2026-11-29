

## 图 2. 一致性管理的拟议模型

![](img/cb34da926220bc9a2225f5ac7bf373c8_309_0.png)

讨价还价模型等也可应用于在分布式计算中分配资源和任务（Buyya, 2002）。在我们的工作中，我们将网格视为计算元素（CE's）和存储元素（SE's）的分布式集合。这些元素完全依赖网络来形成一个站点。该层次模型由两个级别组成（图 2），级别 0 负责控制和管理每个站点内的本地一致性；级别 1 旨在确保网格的全局一致性。图 2 中提出的模型可以用 UML 形式化。相应的 UML 类图在图 3 中说明。该图显示了我们两级层次模型的组成部分。

## 图 3. 拟议模型的类图

![](img/cb34da926220bc9a2225f5ac7bf373c8_309_1.png)

## 图 4. 一致性管理的主要阶段

![](img/cb34da926220bc9a2225f5ac7bf373c8_310_0.png)

拟议的通过三个阶段进行一致性管理的方法：

- 信息收集：收集站点状态的常规信息；
- 分析：基于收集到的信息，计算各种措施以准备一致性管理过程。这些措施可以让我们了解数据网格中的不同情况；
- 决策：基于计算出的度量，触发一致性管理过程的决策。

拟议的副本一致性管理全局过程的主要阶段由图 4 定义。

## 4.1 本地一致性

本地一致性（也称为站点内一致性）：在此级别中，我们找到构成网格的站点。每个站点包含 CE's 和 SE's。复制的数据存储在 SE's 上，并可通过读取或写入操作由 CE's 访问。每个附加额外信息的副本称为元数据（时间戳、索引、版本，...）。控制和一致性管理由选举机制选举的代表确保。

这些代表的目标是处理来自外部环境的读取和写入请求，并通过计算三个度量（见表 1）来控制站点内的分歧程度：每个站点的冲突数率（\(\tau_i\)）、站点内距离（\(D_{local_i}\)）、版本分散（\(\sigma_i\)）。当站点满足以下任一情况时，我们检测其关键情况：

- \(\tau_i >\) 可容忍的冲突数率
- \(D_{local_i} >\) 可容忍的距离
- \(\sigma_i > \sigma_m\) 版本分散的容忍率

| 度量 | 定义 |
| :--- | :--- |
| \( n_i \) | \( Site_i \) 内同一对象的副本数量， |
| \( D_{abs(i)} \) | \( Site_i \) 内副本的版本... - 版本...， |
| \( \tau_i \) | \( Site_i \) 内冲突数率 |
| \( \sigma_i \) | \( Site_i \) 的标准偏差 \( = \sqrt{1/n_i \sum_{i=1}^n (V_{is} - \overline{V_i})^2} \) 其中 \( \overline{V_i} \) 是 \( Site_i \) 内的平均版本 |

## 4.2 全局一致性

此级别也称为站点间一致性，负责网格中数据的全局一致性。每个站点通过相互通信的代表与其他站点合作。可以处理两种情况，第一种情况对应竞争性谈判，在站点出现关键情况后启动。该谈判在两组之间进行（不处于关键情况的稳定代表组和处于危机的代表组）。这是通过招标方式进行的，处于危机的代表通过提供上述描述的度量来接收其他稳定代表的报价。该代表寻找其度量与其接近的代表，下面的算法（算法 1）描述了该谈判的机制：

### 算法 1 招标

```
1: Calculate \(\tau_i, D_{local_i}, \sigma_i\) / * measurements of \(i^{th}\) representative */
2: candidates \(\leftarrow\) false, Nbr_candidates \(\leftarrow\) 0
3: for all elements of the group of sites in crisis do
4: Representative_a \(\leftarrow\) representative of site in crisis
5: j \(\leftarrow\) 1
6: repeat
7: Representative_b \(\leftarrow\) representative of the stable site
8: if ((|\(\tau_a - \tau_b|\) < \(\epsilon\)) \(\lor\) (|D\(_{local_a}\) - D\(_{local_b}|\) < \(\epsilon\)) \(\lor\) (|\(\sigma_a - \sigma_b|\) < \(\epsilon\))) then
9: Nbr_candidates \(\leftarrow\) Nbr_candidates+1
10: end if
11: j \(\leftarrow\) j + 1
12: until j \(\ge\) Number of elements of the group of stable sites
13: if (Nbr_candidates > 1) then
14: candidates \(\leftarrow\) true
15: Algorithm Negotiation
/* Negotiation of candidates */
16: else
17: Propagation of the updates of the stable site to the sites in crisis
18: end for
```

如果存在两个或多个代表候选者（candidates = true），（见算法 1），能够将处于危机的站点置于稳定状态，则进行这些候选者之间的谈判。其中最好的一个是更稳定的那个，并将随后更新处于危机的站点。第二种情况对应各站点代表之间的合作性谈判（见算法 2），由定义的全局一致性周期耗尽启动。

### 算法 2 谈判

```
1: \(\tau_i, D_{local_i}, \sigma_i\) / * measurements of \(i^{th}\) representative for stable site */
2: winner <- first of all sites stable /* Candidate supposed winner */
3: r_i , D_local_i , sigma_i /* measurements of i'th representative */
4: no_candidate <- false
5: for all representatives - (candidate_winner) do
6: if (r_i < r_winner ) ^ (D_i < D_winner ) ^ (sigma_i < sigma_winner ) then
7: winner <- representative_i
8: end if
9: Winner propagates its updates with the sites in crisis
10: end if
```

为此，可以使用两种受市场经济启发的算法，将所有副本置于一致状态：

### 算法 3 荷兰拍卖

```
1: representative_max <- representative having the most recent version
2: version_reserves /* the average of all vectors of versions */
3: r_i , D_local_i , sigma_i /* measurements of i'th representative */
4: no_candidate <- false
5: for all representatives - {representative_max} do
6: if (r_max > r_i) ∨ (D_local_max > D_local_i ) ∨ (sigma_max > sigma_i) then
7: if version_i <= version_reserves then
8: no_candidate <- true
9: else
10: representative_max <- representative_i
11: no_candidate <- false
12: end if
13: end if
14: end for
15: if (no_candidate = false) then
16: representative_max propagates the updates with the whole of representatives
17: else
18: Algorithm English Auction
19: end if
```

荷兰拍卖（算法 3）确保服务质量，其目标是获得最新的副本；它包括寻找版本最大的代表，并将其度量与其他代表的度量进行比较。目标是拥有一个冲突和分歧较少的代表，并将该代表的版本与所有版本向量的平均值进行比较。如果其版本低于或等于 "no_candidate = true"（见算法 3），则进行英式拍卖算法。

### 算法 4 英式拍卖

```
1: representative_min <- representative having the oldest version
2: version_reserves /* the average of all vectors of versions */
3: r_i , D_local_i , sigma_i /* measurements of i'th representative */
4: for all representatives - {representative_min} do
5: if (r_min > r_i) ∨ (D_local_min > D_local_i ) ∨ (sigma_min > sigma_i) then
6: representative_min <- representative_i
```

