

### 表 4-3: 常规优化开关

| 选项 | 描述 |
| :--- | :--- |
| /O1 (~O1) | 针对速度和大小进行优化。此选项与 /O2 非常相似，只是省略了倾向于增加目标代码大小的优化，例如函数内联。当由于代码大小过大导致内存分页成为问题时，此选项通常很有用，例如服务器和数据库应用程序。请注意，/O1 不会启用自动向量化，即使是通过其细粒度开关 /Qvec 单独调用也是如此。但是，在 /O1 中，与数组表示法相关的向量化已启用。 |
| /O2 (~O2) | 针对最大速度进行优化。在大多数情况下，此选项会生成更快的代码。优化包括标量优化；同一源文件中函数/子程序之间的内联和一些其他过程间优化；向量化；以及有助于向量化的少数其他循环优化的有限版本，例如循环版本化和展开。 |
| /O3 (~O3) | 针对进一步提高速度进行优化。这包括所有 /O2 优化，以及其他高级别优化，包括更激进的策略，例如标量替换、数据预取和循环优化等。 |
| /Ox (仅限 Windows) | 全优化。此选项生成快速代码，但不采用 /O2 所采用的一些细粒度选项策略。 |

## 在示例应用程序中使用常规选项

图 4-3 显示了在四个目标平台上运行示例应用程序的结果。

- 选项 /O1（旨在生成更小代码的选项）的运行速度比其他选项慢。
- /O2 选项与更激进的 /O3 或 /Ox 选项之间的性能没有差异。

不能保证更激进的优化选项会使您的应用程序运行得更快。就示例应用程序而言，/O2 似乎是最佳选择。

![](img/6cf231bd95f5ddb5207149d4a602ff55_127_0.png)

图 4-3: 运行示例应用程序的结果

## 使用 /Qopt-report 生成优化报告

编译器可以生成有关已执行哪些优化的报告。默认情况下，这些报告处于禁用状态。启用报告有时可以帮助您识别一段代码是否已被优化。请注意，您使用的粗粒度和细粒度选项决定了应用哪些优化，包括自动向量化。如果通过 /Qparallel 也启用了自动并行化，则还会包含关于循环自动并行化的消息。您可以在第 6 章“在哪里进行并行化”中阅读有关自动并行性和 /Qparallel 选项的更多信息。

### 减小报告大小

单独使用 /Qopt-report 可能会生成相当大的报告。要减小报告大小，您可以：

- 使用 /Qopt-report:n 控制详细程度，其中 n 是 0 到 3 之间的数字。
  - 0 — 不生成报告。
  - 1 — 告诉编译器生成最低详细程度的报告。
  - 2 — 告诉编译器生成中等详细程度的报告。当命令行中未包含此选项时，这是默认的报告级别。
  - 3 — 告诉编译器生成最高详细程度的报告。

- 使用 /Qopt-report-phase 选项选择要生成报告的阶段。

- 使用 /Qopt-report-routine:<string> 选项将报告限制在特定函数中。

表 4-4 显示了与 /Qopt-report-phase 选项一起使用的不同阶段。

### 表 4-4: 报告生成中使用的阶段名称

| 阶段 | 描述 |
|---|---|
| ipo_inl | 来自过程间优化器的内联报告 |
| hlo | 有关高级别优化 (HLO) 的报告，包括循环和内存优化 |
| hpo | 有关高性能优化 (HPO) 的报告，包括自动向量化和自动并行化优化 |
| pgo | 有关基于配置文件的优化的报告 |

### 创建聚焦报告

表 4-4 中的每个阶段都是更小报告的集合——数量太多，无法在此详细说明。如果您只对某个特定阶段感兴趣，可以使用选项 /Qopt-report-phase 生成其中一个较小的报告。按如下运行选项 /Qopt-report-help 将列出所有可用阶段：

```
icl /Qopt-report-help
Intel(R) C++ Intel(R) 64 Compiler XE for applications running on Intel(R) 64,
Version 12.0.3.175 Build 20110309 Copyright (c) 1985-2011 Intel Corporation. All rights reserved.

Intel(R) Compiler Optimization Report Phases usage: -Qopt_report_phase <phase>

ipo, ipo_inl, ipo_cp, ipo_align, ipo_merdref, ipo_lipt, ipo_subset, ipo_ratt, ipo_vaddr, ipo_pdce, ipo_dp, ipo_oprel, ipo_merge, ipo_dstat, ipo_fps, ipo_ppi, ipo_unref, ipo_wp, ipo_di, ipo_peplit, illo_ipo_argprefetching, illo_lowering, illo_strength_reduction, illo_reassociation, illo_copy_propagation, illo_convert_insertion, illo_convert_removal, illo_tail_recursion, hlo_ho_fusion, hlo_distribution, hlo_scalar_replacement, hlo_unroll, hlo_prefetch, hlo_loadalign, hlo_linear_trans, hlo_opt_pred, hlo_data_trans, hlo_string_shift_replace, hlo_ftae, hlo_reroll, hlo_array_contraction, hlo_scalar_expansion, hlo_gen_matmul, hlo_loop_collapsing, hpo, hpo_analysis, hpo_openmp, hpo_threadization, hpo_vectorization, pgo, tcollect, offload, all
```

使用常规优化后，下一步是尝试处理器特定的优化。但是，在此之前，请先通过完成活动 4-2 来尝试常规优化。

## 活动 4-2: 使用常规优化选项构建示例应用程序

在此活动中，您将使用常规优化选项构建清单 4-5 中的代码。

1. 使用 Intel 编译器构建活动 4-1 中的应用程序：

   Linux
   make clean
   make CFLAGS="-O1" TARGET="intel_01"

   Windows
   nmake clean
   nmake CFLAGS="/O1" TARGET="intel_01"

2. 运行程序 intel_01.exe 并记录结果。

3. 使用选项 /O2、/O3 和 /Ox（仅限 Windows）重复步骤 1 和 2。

要查看已执行哪些优化，请使用 /Qopt-report（Windows）或 -opt-report（Linux）选项打开优化报告。

## 步骤 3: 使用处理器特定优化

自动向量化是 Intel 编译器为获得真正快速代码所做出的最重要贡献之一。需要立即说明四点：

- 当您开箱即用（即默认行为）使用编译器时，自动向量化已启用，支持 SSE2 指令。这在所有但非常旧的 Intel 和非 Intel 设备上都是安全的。

- > 您可以通过显式使用一些其他选项来增强自动向量化的优化，超出默认行为。在以下示例中，示例应用程序被重新构建以支持 AVX 指令，当在 Sandy Bridge 笔记本电脑上运行该应用程序时，性能提升了 10%。

- > 如果您在不支持构建时所选自动向量化级别的 CPU 上运行应用程序，程序将无法启动。将显示以下错误消息：`This program was not built to run on the processor in your system.`

- > 您可以让编译器在代码中添加多个路径，以便您的代码可以在低端和高端 CPU 上运行，从而避免出现错误消息或程序中止的风险。本章后面将在“在多种 CPU 类型上运行的应用程序构建”中介绍此主题。

### 什么是自动向量化？

自动向量化利用处理器中的 SIMD（单指令多数据）指令来加快执行时间。最初的 SIMD 指令 MMX（多媒体扩展）是为处理器中驻留的特殊 64 位寄存器编写的。这已被 SSE（流式 SIMD 扩展）取代，SSE 最初于 1999 年引入，并操作 128 位浮点寄存器。图 4-4 显示了从那时起至今 SIMD 的创新。

| 1999 | 2000 | 2004 | 2006 | 2007 | 2008 | 2009 | 2010/11 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| SSE | SSE2 | SSE3 | SSSE3 | SSE4.1 | SSE4.2 | AES-NI | AVX |
| 70 条指令 单精度浮点向量 流式操作 | 144 条指令 双精度向量 8/16/32 64/128 位向量整数 | 13 条指令 复杂数据 | 32 条指令 解码 | 47 条指令 视频 图形 游戏块 高级向量指令 | 8 条指令 字符串/XML 文本处理 压缩比较 CRC | 7 条指令 加密 解密 密钥生成 | 160 条新指令 ~300 条旧版 SSE 指令 整数指令 256 位向量 3 和 4 操作数指令 |

**图 4-4:** SIMD 时间轴

SIMD 指令使用额外宽的 SIMD 寄存器在一条指令中对多个数据元素进行操作。Intel 编译器使用这些 SIMD 指令将自动向量化应用于循环代码。请考虑以下代码片段：

```
#define MAX 1024
float x[MAX];
float y[MAX];
float z[MAX];
for(i = 0; i <= MAX; i++)
z[i] = x[i] + y[i];
```

