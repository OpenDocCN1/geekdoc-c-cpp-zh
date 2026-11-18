

- 低通信和计算开销：在 IOT 环境中，计算和存储能力可能不强大。
- 互认证：任何两个节点可以相互认证。
- 节点在通过认证阶段后可以创建组会话密钥。
- 节点在认证后可以加入服务组并商定组会话密钥。
- 无时间同步问题：在 IOT 环境中，通常很难在所有设备之间提供同步的逻辑时钟。

在本文中，我们提出了一种在 IOT 环境中高效的认证和服务密钥协商方案。在我们提出的方案中，我们不仅可以实现所有安全要求，还可以提供低计算开销和通信开销，因为我们在提出的方案中仅使用单向哈希函数和对称加密。

本文的组织结构如下。在第 2 节中，我们描述了我们提出的方案的预备知识。在第 3 节中，我们介绍了在 IOT 环境中的认证和服务密钥协商方案。在第 4 节中，我们给出了我们提出的方案的安全性分析。我们提出的方案的性能分析在第 5 节中给出。最后，我们在第 6 节中给出结论。

## 2 预备知识

### 单向累加器

单向累加器最初由 Benaloh 和 Mare 在 1993 年引入 [6]。单向累加器是一种具有准交换属性的单向哈希函数。Benaloh 的方案可以在不需要任何可信中心的帮助下提供成员身份测试。单向累加器的定义如下。

### 定义

### 定义 1：单向哈希函数 [6]

*单向哈希函数* 家族是函数的无限集合 $h_l : X_l \times Y_l \rightarrow Z_l$，具有以下属性：

- 1. 存在一个多项式 $P$，使得对于每个整数 $l$，$h_l(x, y)$ 对于所有 $x_l \in X_l$ 和所有 $y_l \in Y_l$ 都可以在时间 $P(l, |x|, |y|)$ 内计算。

- 2. 不存在多项式 $P$，使得存在一个概率多项式时间算法，对于所有足够大的 $l$，当给定 $l$、一对 $(x, y) \in X_l \times Y_l$ 和一个 $y' \in Y_l$ 时，该算法能找到一个 $x' \in X_l$ 使得 $h_l(x, y) = h_l(x', y')$ 的概率大于 $1/P(l)$，其中 $(x, y)$ 在 $X_l \times Y_l$ 的所有元素中均匀选择，$y'$ 从 $Y_l$ 中均匀选择。

### 定义 2：准交换 [6]

函数 \( f : X \times Y \rightarrow X \) 具有准交换性，如果对于所有 \( x \in X \) 和所有 \( y_1, y_2 \in Y \)，\( f(f(x, y_1), y_2) = f(f(x, y_2), y_1) \)。

### 定义 3：单向累加器 [6]

单向累加器家族是单向哈希函数家族，其中每个函数都是准交换的。

## 3 IOT 环境中的认证和服务密钥协商方案

在我们提出的方案中，有三种参与者：组成员、组领导者和密钥生成中心。令 \( KGC \) 表示密钥生成中心，\( node_l \) 表示组的领导者，\( node_i, node_j \) 表示组的成员。在我们提出的方案中，我们令 \( ID_i \) 为 \( node_i \) 的唯一标识，`'i \rightarrow J : Z'` 表示发送者 \( I \) 向接收者 \( J \) 发送消息 \( Z \)，\( E_\alpha(\cdot) \) 表示使用密钥 \( \alpha \) 的安全加密函数，\( D_\alpha(\cdot) \) 表示使用密钥 \( \alpha \) 的安全解密函数，`'*'` 表示常规字符串连接运算符，\( h(\cdot) \) 表示公共安全单向哈希函数[5]，\( h(\cdot) \) 表示公共安全单向累加器哈希函数[6]，\( x \) 表示由 \( KGC \) 秘密保存的主密钥。

### 3.1 注册阶段

假设 \( node_i \) 将其身份 \( ID_i \) 提交给 \( KGC \) 进行注册。如果 \( KGC \) 接受此请求，它将执行以下步骤：

- Step 1: 计算 \( node_i \) 的秘密信息 \( \alpha_i = h(x \parallel ID_i) \)。然后，将 \( \alpha_i \) 发送到 \( node_i \)。

- Step 2: 接收到消息 \( \alpha_i \) 后，\( node_i \) 将 \( \alpha_i \) 存储在其内存中。

### 3.2 创建服务组阶段

如果 \( node_i \) 想要创建服务组以提供服务，她/他将执行以下步骤：

- Step 1: \( node_l \rightarrow KGC : ID_i, N_1, E_{\alpha_i}(gn_l, N_1) \)

- Step 2: \( KGC \rightarrow node_i : E_{\alpha_i}(\gamma_{l,i}, N_1) \)

在第 1 步中，\( node_l \) 选择一个随机数 \( gn_l \)，其中 \( l \) 是 \( node_l \) 的组 ID。然后，\( node_l \) 计算 \( E_{\alpha_i}(gn_l, N_1) \) 并将 \( ID_i, N_1, E_{\alpha_i}(gn_l, N_1) \) 发送到 \( KGC \)，其中 \( N_1 \) 是一个随机数。

在第 2 步中，\( KGC \) 接收到消息后，\( KGC \) 计算 \( \alpha_l = h(x \parallel ID_l) \) 和 \( D_{\alpha_l}(E_{\alpha_l}(gn_l, N_1)) \)。然后 \( KGC \) 检查随机数 \( N_1 \) 是否新鲜。如果是新鲜的，\( KGC \) 计算一个秘密组标签 \( \epsilon_l = h(k_l \parallel gn_l) \) 和组密钥 \( \gamma_{l,l} = \hat{h}(\epsilon_l, ID_l) \)，其中 \( k_l \) 是由 KGC 为组 \( l \) 选择的秘密随机数。然后，KGC 将 \((ID_l \mid\mid gn_l \mid\mid \epsilon_l)\) 存储在其组表中并发布组表 \((ID_l \mid\mid gn_l)\)。然后，KGC 计算 \( E_{\alpha_l}(\gamma_{l,l}, N_1) \) 并将 \( E_{\alpha_l}(\gamma_{l,l}, N_1) \) 发送到 \( node_i \)。

\( node_i \) 接收到消息后，\( node_i \) 计算 \( D_{\alpha_i}(E_{\alpha_l}(\gamma_{l,l}, N_1)) \)。然后，\( node_i \) 检查随机数 \( N_1 \) 是否新鲜。如果是新鲜的，\( node_i \) 将 \((gn_l \mid\mid \gamma_{l,l})\) 存储在其组表中。

### 3.3 加入服务组阶段

如果 \( node_j \) 想要加入服务组，她/他将执行以下步骤：

- Step 1: \( node_j \rightarrow KGC : ID_j, N_1, E_{\alpha_j}(gn_l, N_1) \)

- Step 2: \( KGC \rightarrow node_j : E_{\alpha_j}(\gamma_{l,j}, N_1) \)

在第 1 步中，\( node_j \) 从组表中选择一个组号 \( gn_l \)，其中 \( gn_l \) 由 \( KGC \) 发布。然后，\( node_j \) 计算 \( E_{\alpha_j}(gn_l, N_1) \) 并将 \( ID_j, N_1, E_{\alpha_j}(gn_l, N_1) \) 发送到 \( KGC \)。其中 \( N_1 \) 是一个随机数。

在第 2 步中，\( KGC \) 接收到消息后，\( KGC \) 计算 \( \alpha_j = h(\kappa \mid\mid ID_j) \) 和 \( D_{\alpha_j}(E_{\alpha_j}(gn_l, N_1)) \)。然后 \( KGC \) 检查随机数 \( N_1 \) 是否新鲜。如果是新鲜的，\( KGC \) 找到 \( gn_l \) 的组标签 \( \epsilon_l \) 并计算组密钥 \( \gamma_{l,j} = \hat{h}(\epsilon_l, ID_j) \)。然后，\( KGC \) 计算 \( E_{\alpha_j}(\gamma_{l,j}, N_1) \) 并将 \( E_{\alpha_j}(\gamma_{l,j}, N_1) \) 发送到 \( node_j \)。

\( node_j \) 接收到消息后，\( node_j \) 计算 \( D_{\alpha_j}(E_{\alpha_j}(\gamma_{l,j}, N_1)) \)。然后，\( node_j \) 检查随机数 \( N_1 \) 是否新鲜。如果是新鲜的，\( node_j \) 将 \((gn_l \mid\mid \gamma_{l,j})\) 存储在其组表中。

### 3.4 认证和会话密钥协商阶段

以下步骤是第 \( n \) 次节点认证和服务密钥协商，针对 \( node_i \) 和 \( node_j \)。

- Step 1: \( node_j \rightarrow node_i : ID_j, gn_l, \kappa \)

- Step 2: \( node_i \rightarrow node_j : E_{\alpha_{i,j}}(\lambda, \kappa) \)

- Step 3: \( node_j \rightarrow node_i : E_{sk}(\lambda) \)

在第 1 步中，\( node_j \) 找到一个组 \( l \) 并计算临时组密钥 \( \gamma_{l,j,i} = \hat{h}(\gamma_{l,j}, ID_i) \)。然后，\( node_j \) 找到一个随机数 \( \kappa \) 并将 \( ID_j, gn_l, \kappa \) 发送到 \( node_i \)。

在第 2 步中，\( node_i \) 接收到消息后，\( node_i \) 检查组表中组 \( gn_l \) 的组密钥 \( \gamma_{l,i} \) 是否存在。如果不存在，\( node_i \) 可以运行加入组阶段。如果存在，\( node_i \) 计算临时组密钥 \( \gamma_{l,i,j} = h(\gamma_{l,i}, ID_j) \) 并生成一个随机数 \( \lambda \)。然后，\( node_i \) 计算 \( E_{\alpha_{i,j}}(\lambda, \kappa) \) 并将 \( E_{\alpha_{i,j}}(\lambda, \kappa) \) 发送到 \( node_j \)。

在第 3 步中，\( node_j \) 接收到消息后，\( node_j \) 计算 \( D_{\gamma_{l,j,i}}(E_{\alpha_{i,j}}(\lambda, \kappa)) \) 并检查随机数 \( \kappa \) 是否新鲜。如果是新鲜的，\( node_j \) 计算 \( sk = h(\gamma_{l,j,i} \mid\mid \kappa \mid\mid \lambda) \) 和 \( E_{sk}(\lambda) \)。然后，\( node_j \) 将 \( E_{sk}(\lambda) \) 发送到 \( node_i \)。

