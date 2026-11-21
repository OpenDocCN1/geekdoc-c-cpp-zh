# 高性能计算的 C 与 Java 混合






# 摘要

高性能计算软件，尤其是高性能嵌入式计算（HPEC）软件，通常使用 C 语言进行处理功能以及基础设施功能的开发。基础设施包括通信、处理器/核心分配、任务管理、作业调度、故障检测、故障处理和日志记录。C 语言和优化的汇编语言库用于在尺寸、重量和功耗限制条件下实现最高处理性能。一直存在从专用逻辑和专用可编程处理器转向商品化处理器的趋势。因此，现在有可能考察更强大的软件选项。其中许多功能，尤其是基础设施功能，可以利用 Java™ 框架快速且安全地实现，但有人怀疑性能是否满意。Java 框架拥有广泛的开源和供应商支持，Java 的平台独立性减少了随着硬件和操作系统演进而重新开发功能的需求。

测试表明，Oracle® Java™ 7 标准版（在 Intel 处理器上）在某些问题上的性能可以与 C 相当，前提是谨慎使用动态对象创建，并且应用程序可以承受短暂的启动和预热时间。Java 可以非常快速地调用本机库。借助一些可用的桥接技术，它可以原生分配数据，甚至将其垃圾回收机制扩展到此类数据。尽管调用和利用图形处理单元存在一些额外的 Java 开销，但在测试中，当数据原生分配时，它能够以与原生 C 代码相同的速率利用图形处理单元（GPU）。

Java 计算网格框架提供自动发现、自动故障转移、节点间数据同步、自动数据序列化、多节点工作队列、主动负载监控、自适应负载均衡和动态网格调整大小等功能，如果需要这些功能，可以节省大量开发人员时间。GridGain 易于设置和使用，并为工作分发和节点故障处理提供了许多选项。Akka 和 Storm 相对于高性能社区的消息传递接口（MPI）表现良好，尽管这种比较并不公平，因为 MPI 框架功能与 Java 框架功能之间存在显著差异。在 10 千兆以太网集群上，Akka 和 Storm 每秒实现了 10,000 次异步往返交换，这对于许多应用来说绰绰有余。

还简要调查了 Scala 和 Python，以了解它们相互之间以及与 Java 相比的性能表现。Scala 更新、更简洁，且性能与 Java 相当。Python 更老，性能不如 Java，但拥有广泛的本机库支持和简洁的语法。

混合 Java/C 应用程序是有意义的，并且可以设计得性能良好。这为复杂的高性能应用程序打开了大门，在其中，通过 Java 实现的开发人员生产力可以与 C 和原生定制库所能达到的最终计算速度进行权衡。

本页故意留空。

## 执行摘要

高性能计算软件的开发人员，尤其是高性能嵌入式计算（HPEC）软件的开发人员，编写代码不仅用于计算处理，还用于管理和基础设施任务，例如通信、处理器/核心分配、任务管理、作业调度、故障检测、故障处理和日志记录。HPEC 软件开发需要进行大量的软件开发，以在尺寸、重量和功耗限制条件下获得最高性能。在过去，这些限制往往决定了在专用逻辑和可编程处理器之间的选择。

随着处理器特征尺寸不断缩小，商品化 HPEC 处理器设计中可用的处理器核心数量不断增加，相对于这些限制，处理能力已有显著提高——这导致了从专用逻辑和专用可编程处理器转向商品化处理器的趋势。随着传感器平台的硬件和运行时执行程序的更新，此类软件通常会被丢弃，新版本会被重新设计和重新实现。由于这种额外的处理能力，现在有可能为 HPEC 考察更强大的软件选项——从功能更全面的操作系统到 Java™。Java 框架支持多种硬件和操作系统平台之间的可移植性。利用 Java 框架将减少重新设计和重新实现。存在许多商业和开源 Java 框架，为多处理器基础设施需求提供与硬件无关的现成解决方案。

有人质疑 Java 应用程序是否能提供所需的性能。目标不是取代 C 和优化的汇编库，而是混合使用 Java、C 和这些库。混合应用程序允许设计工程师利用每个组件的优势，预期的总体收益是 Java 增强的代码安全性、可维护性和加速开发。进行了调查以表征从 Java 可能获得的性能。目标是能够基于定量数据的工程权衡来设计混合应用程序。本研究收集了初始特征集的数据。

调查了以下方面：

- Java 在各种计算算法上的表现如何？
- Java 运行时的开销是多少？
- Java 调用原生 C 的各种技术在性能和易用性方面如何比较？Java 内存中的数据与 C 内存中的数据相比，性能影响如何？
- 如何在 Java 中实现并发多核计算，与 C 相比效果如何？
- 如何从 Java 使用图形处理单元（GPU）的处理能力？与从 C 中执行此操作相比，性能如何？
- 鉴于 Java 性能取决于 Java 虚拟机（JVM），其他 JVM 语言的性能是否与 Java 相似？

最初在 C 中实现的四种算法被转换为 Java——矩阵乘法、快速傅里叶变换（FFT）、线性反馈移位寄存器（LFSR）序列生成和红黑树排序。这些算法以不同方式锻炼处理器。矩阵乘法具有带有小计算体和顺序数组索引的嵌套循环。FFT 具有较大的循环体和非顺序数组索引。LFSR 序列需要基于整数的位掩码和布尔运算。红黑树排序高度递归，并需要大量的动态对象创建和清理。

测试在运行 Linux 操作系统的 Intel 四核 x86 系统上使用 Oracle® Java 7 标准版进行。在允许应用程序执行处理路径后收集了所有测试数据，因为 Java 预热后执行速度更快。预热后，Java 矩阵乘法的运行速度快于使用 GNU 编译器在最高优化级别下编译的 C 版本。Java FFT 的性能比 C 慢 20% 到 40%。这可能是因为与矩阵乘法相比，数组索引的使用更复杂且非顺序。在 LFSR 序列生成方面，Java 实现的运行速度比 C 中的快 30%。

前三项测试不需要计算的内存分配。相比之下，红黑树排序测试需要大量使用内存分配来为要插入树中的键和值分配空间。整个树及其内容在每次迭代之间都会被释放，要求垃圾回收系统努力回收未使用的内存。对于小型和中等分配，Java 在插入方面稍快，在检索方面比 C 稍慢。随着分配大小增加，更快的插入速度会变差。

有时 Java 计算更快，有时更慢，这一事实表明：

- 硬件架构，例如缓存大小、指令流水线深度、浮点与整数算术逻辑单元的数量和吞吐量，可能会影响这些发现。
- HPEC 设计师应该测试应用程序内核，以真正了解代码和目标硬件之间的交互作用。不应假设 C 代码总是更快。
- 即使重型计算在 C 中完成，偶发性计算也可能由 Java 处理。最终，更大的考虑可能是数据位于 Java 还是原生一侧，以及需要来回移动多少次。

这些发现证实，Java 的整体性能可以与 C 相当——在 Java 预热之后。通常，高性能计算系统在生产模式下反复运行固定的应用程序软件。因此，随着软件运行较长时间（数小时、数天甚至数周），Java 预热的时间影响可以忽略不计。

即使用户代码未启动多个线程，Java 应用程序也始终会利用多个线程进行运行时维护。在多核机器上，如果主线程与维护线程不共享相同的核心，维护工作对主工作线程的影响可以忽略不计。设计了一项测试来测量维护负载。FFT 和红黑树测试被加装了测量工具，以在处理器核心数量变化时测量工作完成时间。由此确认，当没有动态内存分配时，没有可测量的开销。另一方面，红黑树测试故意在内存非常有限的情况下运行，以迫使每秒进行约七次垃圾回收器操作。影响是计算吞吐量下降 15%。调校良好的应用程序将具有显著较少的垃圾回收器活动。如果垃圾回收器活动每隔几秒才发生一次，那么影响应该按比例减少。可以合理地预期不到 1


百分比影响。请注意，不同的JVM应导致不同的开销。开发者应测量目标平台。

在混合应用程序中，Java可用于通信、处理器/核心分配、任务管理、工作排序、故障检测、故障处理和日志记录。从Java调用原生计算代码是关键。使用低级Java本机接口（JNI）是执行此操作最快，但也是最繁琐且容易出错的方式。Java本机访问（JNA）是调用机制中最慢的，每秒处理几百次调用。JNA易于使用且与平台无关。如果每秒需要数千次或数万次调用，那么BridJ和简化包装器与接口生成器（SWIG）是可能的选择。它们提供相似的性能。BridJ更易于使用（在调查者的意见中），并且可以在各种硬件和操作系统平台上无需外部本机库即可使用。SWIG使用起来更费力，尽管它生成允许基于SWIG的本机库针对任何目标平台编译的C代码。

关于计算并发，Java没有用于并发循环的简单语法。C有OpenMP，它提供相当简洁的语法。在四核机器上对各种工作负载拆分和各种负载进行测试表明，最佳并行计算技术比C的性能低4%到5%。最快的Java并发机制并非Java 7标准版中内置的标准机制。第三方库Javolution和Parallel Java在此处使用的纯计算测试中具有最佳并发性能。这并不降低内置并发机制的价值。它们具有用于计划、定期、延迟和递归任务的功能，这些功能对许多类型的任务是必要的。测试还表明，有时Linux上的性能不稳定，添加更多处理器核心并未减少总体计算时间。然而，通过使用Linux轮询调度运行，这一问题得到了缓解。

可以从Java有效地调用GPU。此处调查的方法利用了一个Java库，该库调用底层原生OpenCL接口到GPU。因此，Java应用程序永远无法比能够直接利用原生OpenCL接口的C应用程序更快。然而，目标是在给定此约束的情况下测试性能。

OpenCL的Java接口库只有少数几个。此处使用了JavaCL。它是由开发上述BridJ调用机制的同一位开源开发者开发的。使用最初由Apple, Inc.开发的GPU优化FFT内核进行的测试表明，与C代码相比，Java代码设置和调用计算内核大约多花费2微秒。C代码大约需要9微秒。然而，由于GPU内核计算与内核设置并行进行，对GPU FFT吞吐量的净影响通常小于2%。请注意，使用这种设置时间，每秒超过数千次的GPU交互是合理的。

五个Java计算网格框架，Parallel Java、Java Parallel Processing Framework、GridGain、Storm和Akka，在10千兆以太网集群上进行了测试。这些框架总体提供自动发现、自动故障转移、节点间数据同步、自动数据序列化、多节点工作排队、主动负载监控和自适应负载平衡等功能，可以节省大量开发者时间。它们彼此之间以及与高性能社区的消息传递接口（MPI）进行了比较，MPI是性能计算的主力。

由于具有更大的灵活性和功能，更复杂的框架预期性能不如MPI。事实上，只有MPI和低级Java套接字输入/输出（I/O）能够以每秒10,000次同步往返交换的速率处理小数据大小。另一方面，Akka和Storm实现了每秒10,000次异步往返交换，并在某些情况下性能优于MPI。在调查者的意见中，GridGain是最容易设置和使用的。吞吐量、功能、生产力和生命周期成本之间的权衡是复杂的，必须针对每个应用程序加以解决。

测试了其他JVM语言，以了解其性能与Java和C相比如何。Python在性能计算世界中用于脚本编写、简洁性和易用性，部分原因是未类型化的变量声明。Python有各种实现，例如解释型的CPython、编译型的PyPy以及运行在JVM上的Jython。Jython 2.7.0在内存结构（红黑树）测试中的性能略快于CPython 2.6.6，但在纯计算（矩阵乘法）上则慢约30%。Jython在调用原生代码时比CPython快一点。CPython通常不会用于计算，Jython也不会。PyPy 1.9在矩阵乘法上比Jython快120倍，但只有Java 7速度的三分之一。

Scala是一种运行在JVM上的较新语言。它可脚本化且简洁。它具有强类型安全性。变量声明比Java更容易编写。它还具有用于函数式编程的强大功能，包括为用户定义的数据类型（如向量和矩阵）声明运算符（如加法、乘法）的能力。这对性能开发者可能具有潜在的兴趣。测试表明Scala具有Java的性能。然而，整数for循环需要替换为while循环，因为Scala的“基于for的”循环机制目前对简单整数循环的优化不如其可能达到的程度。这个问题预计将在即将发布的Scala 2.11中修复。在4字节红黑树插入和检索测试中，Scala的性能优于Java，这是由于一种独特的语言特性，允许将通用算法针对原始数据类型进行优化。

性能始终需要进行测试，并需要收集统计数据来比较和评估替代方案。本研究期间开发的基准代码可用于评估除此处使用的Oracle Java 7标准版和Linux组合之外的Java和操作系统平台。基准已作为开源代码发布在http://jcompbmarks.sourceforge.net。此处开发的计时实用程序已在http://jtimeandprofile.sourceforge.net上提供。一个用于简化从C调用Java的工具已在http://cshimotojava.sourceforge.net上发布。

总体结论是，尽管Java的启动时间比C长，但长期运行的应用程序可以合理地混合使用Java和C代码，并期望获得良好的性能，前提是遵循一些基本的设计准则：

- 在原生端分配数据向量、矩阵和图像，以避免Java到原生转换的开销，如果重复的原生处理将访问数据。对于当今大多数商品平台，BridJ提供了一种易于使用且性能良好的方法来做到这一点。
- 在适当的方法调用粒度级别上设计两者之间的交互。每秒数千次调用可以有效实现，但需要过多交互的设计应受到质疑。
- 通过预分配工作数据结构和缓冲区来尽量减少动态内存分配。保持Java垃圾收集器安静是关键。要注意字符串和迭代器的使用方式，因为如果使用不当，它们可能会无意中导致大量动态内存分配。
- 如果在Java中运行长时间、并行的计算任务，要注意长时间完全加载CPU上的所有核心。除非使用实时调度，否则性能可能会下降。
- 为Java预留预热时间。设计代码以允许关键代码路径作为启动的一部分得到执行。

Java和JVM可以成为高性能工具箱的一部分，适用于运行时间足够长以允许Java 7 Hotspot预热优化“生效”的应用程序。混合Java/C开发可以利用Java的生产力和代码安全性以及C的速度，构建性能良好、充分利用稀缺开发资金并利用广泛Java资源的解决方案。




# 致谢

感谢 David Koester 和 Brian Sroka 在审阅数据和发现方面提供帮助，并分享他们在高性能嵌入式计算方面的经验和观点。感谢 Amy Lee Kazura 在实现一些计时和分析库方面提供协助。感谢 Evy MacDade，她早期的相关研究帮助聚焦了这项工作。感谢 Claire Cragin 对本报告进行了最为认真的审阅。

# 1 简介

## 1.1 动机和目标读者

本工作面向高性能代码开发人员，尤其是高性能嵌入式计算（HPEC）应用的开发人员。HPEC 可涵盖从基于较小只读存储器（ROM）的设备到更大型多板、基于磁盘、即插即用系统的范围。本研究专注于后者。

HPEC 软件不仅包括计算处理，还包括用于通信、处理器/核心分配、任务管理、作业调度、故障检测、故障处理和日志记录的管理和基础设施软件。HPEC 软件开发需要进行大量的软件开发，以在尺寸、重量和功耗限制方面获得最高性能。在过去，这些限制往往决定了在专用逻辑或可编程处理器之间的选择。

随着时间的推移，处理器特征尺寸不断缩小，通用处理器设计中可用的处理器核心数量不断增加，相对于这些限制，处理能力已得到显著提升——这导致了从专用逻辑和专用可编程处理器转向基于通用处理器的趋势。随着传感器平台的硬件和运行时执行程序被更新，此类软件通常会被丢弃，新版本会被重新设计和重新实现。由于这种额外的处理能力，现在可以为 HPEC 应用更强大的软件选项——从功能更全面的操作系统到 Java™。Java 框架支持多种硬件和操作系统平台之间的可移植性。使用 Java 框架将减少重新设计和重新实现。存在许多商业和开源 Java 框架，为多处理器基础设施需求提供与硬件无关的现成解决方案。Java 在缺陷更少、代码安全性增强以及跨互联网规模的框架、库和工具存储库进行代码重用方面的潜力不容忽视。此外，还有一大批 Java 开发人员人才库可供开发利用。

本报告的前提是，可以混合使用 Java 和 C（以及优化的本地库）并保持良好性能。问题是如何混合？Java 单独运行性能是否良好？是否存在最适合在其中一种语言中实现的算法？如果 Java 调用 C 或本地库，开销是多少？编写 Java 代码的最佳方式是什么？由于动态内存分配和垃圾回收器的自动清理，应该预期多大的性能“损失”？

要混合使用 Java 和 C，设计工程师将希望根据对这些权衡可能对性能意味着什么的初步定量预期来进行设计权衡。本报告通过以不同方式测试基于 Oracle® Hotspot™ 的 Java，并将结果与等效 C 代码的结果进行比较，试图量化其中一些预期。本报告还记录了能够产生高性能 Java 代码的编码模式。

当今的处理器系统通常包括可从主中央处理器（CPU）调用的图形处理单元（GPU）。本报告再次提供定量实验结果，以确定在使用 GPU 时可能预期多少 Java 开销。

嵌入式即插即用系统通常利用多个处理节点来处理负载并提供冗余和/或故障转移能力。本报告探讨了 Java 的能力



计算网格框架，以了解它们能提供什么以及可能获得什么样的性能。

本报告的目的并非取代 C，而是要解决 Java 毫无疑问很慢这一仍然存在的观念。Java、C 和本地库的精心组合可以利用 Java 的生产力和代码安全性以及 C 的速度，构建运行良好并充分利用日益稀缺的开发资金和可用 Java 人才的解决方案。

## 1.2 关于高性能嵌入式计算系统

嵌入式系统的特点是在设计时只运行少数已知应用程序——以交钥匙生产模式。作为生产系统，它们重复运行经过认证的应用程序，最终用户不得重新编程或更改它们。它们具有固定的运行时要求，或至少对输入速率、处理负载和输出速率有定义的界限。它们之所以被称为嵌入式，是因为它们与更大的面向任务的系统或传感器共置或是其一部分。嵌入式系统可以很小，例如手机内部，也可以由多个机架设备中的多个处理器节点组成。本研究更关注中等规模的系统。

## 1.3 为什么选择 Java？

Java 由 Sun Microsystems（现为 Oracle）在 20 世纪 90 年代初设计，作为开发相互连接的小型嵌入式设备软件的一种方式。1995 年 Java 公开发布，迅速引起开发者社区的关注。与 C 相比，Java 提供：

- 用于控制流的类似语言语法
- 带自动垃圾回收的无泄漏内存管理，缓冲区溢出/下溢安全
- 对象结构。社区已接受对象作为处理复杂数据结构和大型模块化软件设计的关键方式。
- 具有用于跨线程同步和锁定的语言构造的内置线程模型
- 与处理器和操作系统无关的网络通信和数据结构序列化的标准支持
- 数值类型的标准长度
- 包、类、文件、变量命名约定，已被开发者社区广泛接受并通常实现
- 与处理器和操作系统无关的字节码格式，便于跨开发、测试、部署和分布式系统（包括异构计算系统）进行代码构建、部署和移动
- 许多开发工具可用（包括免费）。

最后一点对某些项目有深远的好处，因为开发者在大部分开发过程中不必“位于”确切的目标硬件上。HPEC 硬件通常可针对外形尺寸和电源需求进行专门化。在几乎任何机器上开发和测试代码的能力，可以使许多项目摆脱由少量特殊配置系统所造成的瓶颈。

## 1.4 为什么不选 Java？

如本报告正文所讨论，Java 应用程序启动可能比其他语言慢。另一方面，高性能代码通常运行时间较长。运行时间越长，启动时间就越不重要。

Java 抖动导致执行时间不固定。实时 Java 系统供应商拥有 Java 编译器和运行时环境来解决此问题。典型的桌面 Java（可能是用于开发的那个）可能具有不固定的执行时间，但目标运行时环境可以具有更可预测的执行时间。然而，作者的经验是，虽然某些实时 Java 系统可以实现显著的可预测性，但它们通常以牺牲整体速度为代价。

Java 在很大程度上由于没有 C 头文件（通常用于定义结构和方法签名），因此比 C 更简洁。Java 不如 Ruby、Python 和 Scala 等其他语言简洁。MATLAB® 等语言在许多类型的数值处理方面要简洁得多。

简洁性是可取的，但代码安全性也是，而这两者往往相互冲突。至少有一项研究² 表明，代码中的缺陷率更多取决于单个程序员编写的代码行数，而不是语言。作者使用 Scala 的经验表明，同一函数可以用大约四分之三的代码行数来编写。在一项实验³ 中，Ruby 也需要大约四分之三的代码量，而 Python 则大约需要一半的代码量。

## 1.5 研究目标

本研究不是对语言或框架的全面比较。重点在于展示 Java（以及更广泛地说 Java 虚拟机 (JVM)）在性能处理中可以发挥良好作用。目标是通过量化不同类型代码的性能来了解其表现如何。有了定量的理解，开发者就可以就如何混合使用 Java 和 C 做出更好的工程权衡。下一节开始分析，探讨 Java 在不同算法上的性能。

¹ MATLAB 是 The MathWorks, Inc. 的商标。
² Hatton, Les. “为什么缺陷密度曲线随组件大小呈 U 形？” 发表于 IEEE Software，1996 年 4 月 27 日。
<http://www.leshatton.org/wp-content/uploads/2012/01/Ubend_IS697.pdf>
³ Nene, Dhananjay. “性能比较 – C++/ Java / Python / Ruby / Jython / JRuby / Groovy.”
<http://blog.dhananjaynene.com/2008/07/performance-comparison-c-java-python-ruby-jython-jruby-groovy/>

本页故意留空。

# 2 单节点上的 Java

本节介绍了在 C 和 Java 中使用“相同”代码进行的多项测试的结果。使用了下文描述的四核 64 位系统。测试已在互联网上公开，以便读者可以测试自己的平台。⁴

下一节描述了为本研究设计的测试是如何准备的。

## 2.1 方法

本研究设计了以下基准测试：

- 在 Java 和 C 中测试相同的实现
- 收集性能指标，以尝试描述哪种语言在什么情况下表现最佳
- 比较存在的替代方案。

花费了大量时间来确保测试在两种语言中以等效方式实现，以避免因实现差异而扭曲结果。如果将使用 Java HashMap 的算法与使用标准模板库 hash_map 的“相似”C 程序进行比较，人们就会对实现差异的影响及其是否显著感到困惑。

由于 Java 是面向对象的并且具有垃圾回收，而 C 不是，因此将 C 代码翻译成 Java 比反过来更容易。C 数据类型、结构体和方法可以相当直接地翻译成 Java。本研究在开源代码中搜索了用 C 实现的算法，并将其转换为 Java。做了一些小的更改。例如，C 中用作真/假条件的整数标志在 Java 中更自然地实现为布尔变量。

嵌入式计算应用程序通常以模式运行很长时间。一旦确定了输入源和输出接收器，处理流程通常会以一定速率连续重新应用很长时间。长达数小时的长期稳态吞吐量比启动时间和初始化更重要。本研究基准测试中收集的测试和指标关注于预热后的 Java 行为。

Java 和 C 都具有纳秒分辨率的定时应用程序编程接口 (API)——尽管硬件平台不一定具有纳秒精度的时钟源。当希望反复计算经过时间、平均时间和时间标准差的定时统计信息时，与这些 API 交互可能很乏味。出于此原因，开发了一个更高级别的定时实用程序，以便在将 C 代码翻译成 Java 时，定时插桩也可以轻松翻译。

## 2.2 关于测试平台

本研究中展示的结果是在四核 Intel Core 2 Quad Q9650 @ 2.99 GHz 上运行的。操作系统是 Linux，内核版本为 2.6.32-220.17.1.el6.x86_64。C 代码使用 GCC 版本 4.4.6 并带有选项“-O3”编译。该机器未运行图形桌面，以最大限度地减少干扰。测试平台有一个

⁴ “Java/C 比较基准测试”，<http://jcompbmarks.sourceforge.net>



时钟粒度为 34 纳秒。C 代码测得的样本间抖动约为 18 纳秒。

Java 运行在 Oracle 的 Java SE 7 下——Java(TM) SE 运行时环境 (build 1.7.0_02-b13)；Java HotSpot(TM) 64 位服务器 VM (build 22.0-b10, 混合模式)。其他版本和供应商的 JVM 被选择性地用于验证观察结果的一致性，尽管这些结果未在此报告。对于大多数测试，使用了以下 Java 命令行标志：

```
-Xms500m -Xmx1500m -Xincgc -XX:+UseCompressedOops -XX:+UseNUMA -server
```

由于存在多个 Java 厂商，必须谨慎对待本报告的结论，即这些结论仅适用于 Oracle Java 7。其他厂商的 JVM 将具有不同的执行特性，尤其是在抖动、速度和垃圾回收器可预测性/行为之间的权衡方面。

## 2.3 Java 初始化与预热

众所周知，Java 标准版的启动速度较慢。公平地说，人们认识到有些厂商有预编译并显著缩短启动时间的方法³。然而，以下讨论将仅限于 Oracle Java 7 标准版。

在标准版下，代码的首次执行比后续执行慢，原因有多种。一个原因是类加载。Java 类在运行时按需逐个加载。在 C 中，链接器合并的整个代码段作为一个单元加载。在 Java 中，单个类文件按需加载，这可能需要更多的磁盘输入/输出 (I/O)。规范还要求在加载类时进行各种代码验证和验证。

启动缓慢的第二个原因是静态初始化。编译后的 Java 代码（与平台无关）不是可以简单加载到内存中的内存映像。内存映像是与平台相关的。因此，诸如初始值非零的静态整数变量等初始化，实际上需要执行代码才能达到其初始值。

加载后，执行由自适应即时 (JIT) 编译器——Hotspot⁶ 监控。Hotspot 在代码运行时主动收集执行统计信息。Hotspot 可能会决定，最初以解释方式运行的代码应在内存中重新编译为本机代码，以获得更好的性能。可以安全内联⁷ 的方法调用，其代码可以移动到其他方法中，以避免将参数放入堆栈和执行

⁵ 某些 JVM（例如 IBM 的⁸ J9）提供选项以改善初始加载时间。它们使用预先编译器 (AOT) 和已编译类缓存，以减少以解释模式运行代码的需求。尽管它们加快了初始执行时间，但如果还使用主动分析、运行时代码优化和内存中重新编译，代码随时间推移仍可变得更快。
⁶ “Java SE HotSpot 概览。” Oracle Technology Network. <http://www.oracle.com/technetwork/java/javase/tech/index-jsp-136373.html>
⁷ Toshio Suganuma, Toshiaki Yasue, Motohiro Kawahito, Hideaki Komatsu, and Toshio Nakatani. 2001. 面向 Java 即时 (JIT) 编译器的动态优化框架。载于第 16 届 ACM SIGPLAN 面向对象编程、系统、语言与应用会议 (OOPSLA '01) 论文集。ACM，纽约，纽约，美国，180-195。DOI=10.1145/504282.504296 <http://doi.acm.org/10.1145/504282.504296>

方法调用。还有其他优化。因此，使用 Hotspot 的 JVM 通常在代码运行一段时间后会运行得更快。

“Java 预热”这一短语表明，Java 在加载和初始处理阶段之后运行得更快。在本研究中，收集并呈现的统计数据要么是预热后的，要么同时呈现未预热和预热后的结果。如果后续性能良好，对于长时间运行的应用程序，可以容忍预热时间。

预热效果在图 2-1 中得到说明。该图显示了纯内存算法（无 I/O）的连续迭代执行时间。在每次迭代中，会创建一棵空红黑树，并使用一系列键值插入将其填充。还会执行并计时一系列 get 操作。第一次迭代耗时过长，因此未绘制，以避免“饱和”垂直轴。第 2 到 26 次迭代耗时 0.16 到 0.3 微秒 (µs)。在第 27、46、94 和 301 次迭代时，此值分别变为 0.08、0.22、0.020 和 0.010 µs。最终速度远快于早期速度。表 2-1 显示了计算的加速比，具体取决于将哪次迭代与最终结果进行比较。

### Java 预热对执行时间的影响

![](img/81c9dc4f446215f3827ad5c523130d89_24_0.png)

### 图 2-1. Java 预热提升速度

### 表 2-1. 预热带来的相对加速比

| 参考迭代 | 相对于参考的加速比 |
| :--- | :--- |
| 第一次迭代（包括工作方法首次调用时的类加载） | 1400:1 |
| 9 | 30:1 |
| 27 | 8:1 |
| 60 | 27:1 |
| 150 | 2:1 |

最后需要注意的是，Java 运行时 API 包含一个类 java.lang.Compiler，其中带有方法可指导运行时编译指定的类。但是，该行为的实现是可选的。JVM 可能将这些实现为“无操作”。特别是 Oracle Java 7 标准版似乎将这些实现为无操作。

## 2.4 抖动原因

在非实时操作系统中运行的本机 C 应用程序将受到时钟中断、I/O 中断、其他操作系统中断、调度不规则等的影响。实时操作系统具有在应用程序线程运行时抑制这些中断的功能，并/或确保中断由未专用于应用程序的内核处理。请注意，Linux 内核有将常规系统限制在特定内核上的方法，以及将特定进程附加到特定内核上的方法。⁹

Java 应用程序受到相同来源以及其他来源的影响。如上所述，动态类加载和初始化会导致初始加载耗时较长。在解释模式下运行的代码即使在同一代码的连续执行之间也可能出现初始抖动。¹⁰ 由 JIT 编译的代码在对频繁使用的代码应用越来越多优化时，其速度可能会发生变化。存在会放弃运行时调优的实时 Java 环境，但这些环境也放弃了最终速度潜力，以便实现执行时间可重复性。最后，垃圾回收器的工作可能要求执行线程暂时停止，而垃圾回收器正在移动数据，或者垃圾回收器正在与当前线程竞争所需的 CPU 时间。

下面介绍的许多测试会收集 Java 和 C 的计时抖动统计数据。这些数据作为对实时软件开发人员的潜在益处提供¹。许多高性能代码更关注吞吐量而非抖动。实时高性能开发人员可能还会对调度抖动感兴趣，尽管最好在实时操作系统的上下文中进行测试，而这些测试未使用实时操作系统。

## 2.5 迭代计算 – 矩阵乘法

设计了一个基准测试来测试 C 和 Java 中计算密集型算法的执行情况。编写了一个矩阵乘法测试。该测试使用单个数组来保存矩阵系数，这与向量和矩阵软件包中常见的做法一致。这避免了多维间接寻址。

两种语言中都实现了相同的矩阵乘法内核。Java 矩阵乘法内核如清单 2-1 所示。C 内核几乎相同，只是结构引用的语法不同，例如 a->data[indexA] 而不是 a.data[indexA]。

### 清单 2-1. Java 矩阵乘法内核

```
/*
 * c = a * b
 */
public static void mult( Matrix a , Matrix b , Matrix c ) {
    int aIndexStart = 0;
    int cIndex = 0;
    for( int i = 0; i < a.nRows; i++ ) {
        for( int j = 0; j < b.nCols; j++ ) {
            double total = 0;
            int indexA = aIndexStart;
            int indexB = j;
            int end = indexA + b.nRows;
            while( indexA < end ) {
                total += a.data[indexA] * b.data[indexB];
                indexA += 1;
                indexB += b.nCols;
            }
            c.data[cIndex++] = total;
        }
        aIndexStart += a.nCols;
    }
}
```

对 N 从 10 到 88 的两个 N×N 矩阵相乘的时间进行了计时。收集了 10,000 次矩阵乘法的统计数据。图 2-2 比较了 C 和 Java 的矩阵乘法性能。Java 的计时是在“预热”后收集的。





![](img/81c9dc4f446215f3827ad5c523130d89_27_0.png)

### 图 2-2. 矩阵乘法吞吐量，C 和 Java

在 40 ≤ N ≤ 60 的范围内，Java 的计算吞吐量通常比 C 高出约 3 个百分点。在 75 ≤ N ≤ 88 的范围内，这一差距达到了约 10 个百分点。图 2-3 显示，执行时间抖动（以执行时间的标准差衡量）两者相当。C 和 Java 的抖动与平均执行时间的比率（如图 2-4 所示）也非常接近。

![](img/81c9dc4f446215f3827ad5c523130d89_27_1.png)

### 图 2-3. 矩阵乘法执行时间抖动，C 和 Java

NxN 矩阵乘法

![](img/81c9dc4f446215f3827ad5c523130d89_28_0.png)

### 图 2-4 矩阵乘法时间，抖动占均值百分比，C 和 Java

Java 相对于 C 的略微更好的性能在不同的基于 Intel 的机器上得到了验证（Mac 四核 i7 带超线程(12)）。Java 的微弱优势需要放在合适的背景下来看。性能细节会随不同的硬件、L1 和 L2 缓存大小及速度等而变化。然而，至少可以说 Java 的性能与 C 相当。可以假设，代码的特性使得 Hotspot 能够很好地优化 Java 代码。这是一个纯计算算法，具有以下特性：

- 小代码内核
- 循环边界固定或易于由编译器确定
- 数组索引使用简单递增，部分循环中某些递增量为常量
- 计算内核中无内存分配/释放

将此与条件不那么简单的算法进行比较很有趣。下一节将对此进行说明。

## 2.6 迭代计算 – 快速傅里叶变换

快速傅里叶变换（FFT）代码被用于比较 Java 和 C 在比前一节矩阵乘法更复杂的计算算法上的表现。由于目标是比较相同的实现，因此选择了可以轻松翻译成多种语言的简单代码。使用了哥伦比亚大学现有的未优化 FFT 实现，并对其进行了调整以用于测试。它最初是用 C^13 实现的，并被翻译成了 Java。它使用复数数据，并实现了原地、基数-2-分治算法。

对数据长度从 2^6（64）到 2^18（262,144）的 FFT 变换进行了计算。对于每个数据长度，都对数千次变换进行计时以收集执行时间统计信息。Java 和 C 的性能如图 2-5 所示。抖动如图 2-6 所示。对于好奇且熟悉 FFT 的读者，图中还显示了在相同硬件上优化的单线程“西方最快傅里叶变换”（FFTW）^14 代码的结果。FFTW 有助于确定硬件的极限，但除此之外不应进行比较。从图中可以清楚地看出，C 或 Java 的 FFT 实现都不如 FFTW 高效。

![](img/81c9dc4f446215f3827ad5c523130d89_29_0.png)

### 图 2-5. C 和 Java FFT 速度比较

Java 代码的执行速度为 C 代码速度的 60% 到 85%。这似乎与前一节矩阵乘法基准测试的结果不一致。然而，如果查看源代码（如清单 2-2 所示），代码的特性与矩阵乘法不同：

- 代码内核更长。
- 使用的数组索引更多。
- 数组索引递增不是顺序的，这使得运行时进行的代码分析更难以预测。
- 非顺序数组数据访问
- 循环边界是外层循环的更复杂函数。
- 数组查找更多。

Java 的安全特性之一是检查所有数组索引以确保它们在范围内。在简单循环^15 中，编译器可以分析索引边界并在循环执行前一次性检查它们。如果无法确定边界，则 Java 必须检查每个数组索引，这可能会带来显著的性能惩罚。然而，由于资源限制，未验证此处此因素的具体影响程度。

![](img/81c9dc4f446215f3827ad5c523130d89_30_0.png)

### 图 2-6. C 和 Java FFT 抖动比较

15 Würthinger, Wimmer, Mösenböck. “面向 Java HotSpot™ 客户端编译器的数组边界检查消除。” 第 5 届 Java 编程原则与实践国际研讨会论文集，第 125–133 页。PPPJ 2007，2007 年 9 月 5–7 日，葡萄牙里斯本。<http://ssw.jku.at/Research/Papers/Wuerthinger07/Wuerthinger07.pdf>

### 清单 2-2. Java FFT 内核

```
public void fft(double[] x, double[] y) {
    // Bit-reverse
    int j = 0;
    int n2 = n/2;
    for (int i=1; i < n - 1; i++) {
        int n1 = n2;
        while ( j >= n1 ) {
            j = j - n1;
            n1 = n1/2;
        }
        j = j + n1;

        if (i < j) {
            double t1 = x[i];
            x[i] = x[j];
            x[j] = t1;
            t1 = y[i];
            y[i] = y[j];
            y[j] = t1;
        }
    }
}

// Butterflies
int n1 = 0;
int n2 = 1;

for (int i=0; i < m; i++) {
    n1 = n2;
    n2 = n2 + n2;
    int a = 0;

    for (int j=0; j < n1; j++) {
        final double c = cos[a];
        final double s = sin[a];
        a += 1 << (m-i-1);

        for (int k=j; k < n; k+=n2) {
            final double t1 = c*x[k+n1] - s*y[k+n1];
            final double t2 = s*x[k+n1] + c*y[k+n1];
            x[k+n1] = x[k] - t1;
            y[k+n1] = y[k] - t2;
            x[k] = x[k] + t1;
            y[k] = y[k] + t2;
        }
    }
}
}
```

## 2.7 位操作

前两个部分对 Java 和 C 在纯计算算法（从内存操作）上的表现进行了定量比较。本节探讨了 Java 和 C 中的位操作，而不显式使用低级位置位和位清除机器指令。这意味着使用与、或、异或和取反等操作，对整数变量进行操作以测试或更改单个位的状态。

基于生成线性反馈移位寄存器^16（LFSR）序列和著名多项式^17, 18 设计了一个位操作密集型基准测试。在测试的每次迭代中，都会生成由 3 到 19 阶多项式导出的整数序列。这些序列对应长度从 7 到 524,287。用于保存序列的数组是预先分配的，因此基准测试计时不受内存分配的影响。

图 2-7 显示了结果。柱状图的高度表示平均运行时间。标准差叠加在柱状图上。Java 版本运行速度快近 30%。作为一项相关研究，代码被修改以查看测量时间中有多少是由于包装实际位操作内核的各种循环造成的。清单 2-3 显示了实际计算 LFSR 值的 fill() 方法的内容，而清单 2-4 显示了一个替代的“简单”fill() 方法，它跳过了移位、与和异或操作。图 2-8 比较了“简单”填充的性能。对于简单填充，Java 代码快 4%。

LFSR 序列生成

![](img/81c9dc4f446215f3827ad5c523130d89_32_0.png)

### 图 2-7. LFSR 序列生成比较

### 清单 2-3. 生成线性递归序列的内核

```
private void fill() {
    int poly = 0;
    int[] taps = coefs[order];
    for (int i : taps) {
        poly |= (1 << ((i-1)));
    }

    int lfsr = 1;
    int i = 0;

    do {
        if (((lfsr & 1) == 1){
            lfsr = (lfsr >>> 1) ;
            lfsr ^= poly;
        }
        else {
            lfsr = (lfsr >>> 1);
        }
        values[i] = lfsr;
        i ++;
    } while(i < length);
}
```

### 清单 2-4. 简单填充的内核

```
private void fill() {
    int i = 0;
    do {
        values[i] = i;
        i ++;
    } while(i < length);
}
```

![](img/81c9dc4f446215f3827ad5c523130d89_34_0.png)

### 图 2-8. 简单序列生成比较

LFSR 内核的更大改进表明，Java 实现中测得的性能提升实际上归因于代码位操作部分的执行改进，而不仅仅是测试夹具的循环代码。当然，通过调优的 C 代码应该可以在此测试中匹配并超越 Java 的性能。但是，“通用”Java 代码可以匹配 C 的性能这一事实是重要的。不应得出结论：Java 在这种代码中始终更快。在不同硬件上，实际相对性能将取决于 CPU 整数逻辑单元、地址预取逻辑和内存速度的详细交互。本研究者的结论仅是 Java 的性能与 C 相当。

## 2.8 内存中数据结构创建

设计了一个基准测试，以比较 C 和 Java 在涉及创建内存结构并反复“遍历”这些结构的算法上的表现。所选算法是红黑树结构。红黑树是一种二叉搜索树，它维护按键排序的键到值的映射。添加键时，必须遍历旧结构以找到插入新键值对的正确位置。偶尔，结构的部分需要重新平衡。

选择了 Emin Martinian^19 现有的红黑树 C 实现。该 C 代码编写用于处理任何类型和长度的键和值。为了容纳任何类型和长度的键，该算法允许用户提供与键类型匹配的比较器函数。本测试使用了 4 字节整数键。该算法尽可能直接地翻译成了 Java。编写了一个测试驱动程序，以伪随机生成键并使用它们

19 Martinian, Emin, “红黑树 C 代码。” <http://web.mit.edu/~emin/www.old/source_code/red_black_tree/index.html>





插入和检索。在给定运行中，值具有固定长度，该长度可以在不同运行之间更改。不同运行中使用了4字节、512字节和2048字节的长度。在检索时，测试使用相同的伪随机键序列。这意味着所有获取的键都已知存在于树中。

插入测试的结果如图2-9所示。显示了三种C插入耗时。第一种包括分配树、键和数据的时间。第二种在此基础上增加了在重复试验之间释放树内存的时间。在Java中无法控制垃圾回收何时进行，因此Java性能线包含内存回收。第三种使用calloc而不是malloc，以考虑使用前清除内容的时间。Java在分配时总是会清除数据内容作为副作用。总体而言，这三种耗时有助于将C与等效的Java耗时进行比较。

### 红黑树插入，C & Java

![](img/81c9dc4f446215f3827ad5c523130d89_35_0.png)

图2-9. 向红黑树插入

插入到树中的“值”是整数数组，其大小在每次测试运行中固定。可以看出，对于4字节和512字节的情况，Java性能与C相当。对于2048字节的情况，Java实现性能较差。由于每次测试运行使用相同的键序列，Java执行时间的差异似乎是由于与长度相关的内存分配和回收开销所致。

将插入测试的“C + free”耗时与Java耗时进行比较显示，使用4字节值时Java快42%，使用512字节值时快1%，使用2048字节值时慢三倍。

检索测试的结果如图2-10所示。有趣的是，对于两个较小的值大小，Java慢约5%，但对于大值大小，Java快18%。

### 红黑树检索，C & Java

![](img/81c9dc4f446215f3827ad5c523130d89_36_0.png)

图2-10. 从红黑树检索

## 2.9 Java开销

本节试图量化JVM消耗了多少处理器能力，以及其中有多少开销是由于垃圾回收造成的。这可以针对任何特定情况进行，但无法推广研究结果，因为很大程度上取决于应用程序在做什么。尽管如此，还是针对两种情况设计了测试。一种情况没有动态分配的内存。另一种情况有大量动态分配和释放的内存，并通过选择较小的Java堆大小来强制频繁垃圾回收，从而迫使大量垃圾回收器活动。

本报告不会尝试描述所有Java内存和垃圾回收器选项或量化其影响。有许多关于调优垃圾回收器的信息来源。20 21 22 23 24

20 (Java 6) "Java SE 6 HotSpot™ 虚拟机垃圾回收调优." Oracle Technology Network. <http://www.oracle.com/technetwork/java/javase/gc/tuning-6-140523.html>
21 (Java 7) "垃圾优先垃圾回收器." Oracle Technology Network. <http://www.oracle.com/technetwork/java/javase/tech/g1-intro-jsp-135488.html>
22 (Java 7) Bruno, Eric, J., "G1: Java的垃圾优先垃圾回收器," <http://www.drobbins.com/jvm/g1-java-garbage-first-garbage-collector/21940161>
23 Jiva, Azeem, 2009, "Java垃圾回收调优的简便方法," AMD Developer Central. <http://developer.amd.com/Resources/documentation/articles/pages/Easy%20Ways%20to%20do%20Java%20Garbage%20Collection%20Tuning.aspx>
24 Carr, Sean, "Java垃圾回收调优历险记," <http://blog.rapleaf.com/dev/2011/12/07/adventures-in-java-garbage-collection-tuning/>

还要注意，命令行调优标志25 26 27 28取决于JVM提供商。此外，垃圾回收器使用的算法在每个新主要版本（如Java 7）发布时可能会发生重大变化。当然，减少垃圾回收器影响的最佳方法是尽可能避免创建垃圾。

在没有图形用户界面的Java应用程序中，应用程序的线程和JVM垃圾回收器是处理器时间的最大用户。还有其他JVM线程，但它们消耗的时间很少。如果有足够的CPU核心，那么垃圾回收器的大部分工作不会干扰主线程的工作。如果只测量主线程的性能，就无法获得开销的真实测量值。

本研究将开销定义为完成计算工作负载所需时间增加的百分比。在此开发的测试中，用于执行Java工作的线程数是一个命令行参数。Java应用程序使用的核心数也可以在运行时通过使用Linux的"taskset"命令来限制。

对无内存分配情况和“重”内存分配/释放情况进行了性能测量。无内存分配测试使用上述其他测试中使用的纯Java FFT，对8192点FFT进行了120,000次迭代。重内存分配测试对红黑树插入测试进行了400次迭代。对于该情况，通过实验选择了Java堆大小，以使每秒产生约7.5次垃圾回收事件。请注意，插入测试既通过丢弃重复键，又通过在每次迭代后完全丢弃整棵树来产生垃圾。

结果如表2-2所示。无内存测试的两线程和三线程版本之间存在微小且无显著差异。在没有内存分配（且没有图形用户界面）的情况下，Java开销为零。内存密集型测试表明有15%的开销。

25 "Java HotSpot VM选项." Oracle Technology Network. <http://www.oracle.com/technetwork/java/javase/tech/vmoptions-jsp-140102.html#GIOptions>
26 "JVM命令行选项." IBM Linux Java v7用户指南. <http://publib.boulder.ibm.com/infocenter/java7sdk/v7r0/index.jsp?topic=%2Fcom.ibm.java.lnx.70.doc%2Fdiag%2Fappendixes%2Fcmdline%2Fcommands_jvm.html>
27 Bailey, Gracie, Taylor. "WebSphere Application Server V8中的垃圾回收，第1部分：代际作为新默认策略." IBM developerWorks. 2011年6月. <http://www.ibm.com/developerworks/websphere/techjournal/1106_bailey/1106_bailey.html>
28 Biron, Benjamin, and Ryan Sciampacone. "实时Java，第4部分：实时垃圾回收." IBM developerWorks. 2007年5月. <http://www.ibm.com/developerworks/java/library/j-rtj4/>

表2-2. 内存分配密集型测试中的JVM开销

| 情况（全部使用两个计算线程） | 内存密集型测试 | 无内存测试 |
|---|---|---|
| 2个核心 | 178秒（15%） | 155.79秒（0%） |
| 3个核心 | 155秒 | 155.70秒 |

## 2.10 单核Java总结

最初用C实现的四种算法被转换为Java。矩阵乘法具有嵌套循环，循环体较小且数组索引是顺序的。FFT具有中等大小的循环，但数组索引是非顺序的。LFSR序列需要基于整数的位掩码和布尔操作。红黑树排序高度递归，需要大量动态对象创建和清理。

预热后，Java矩阵乘法运行速度略快于使用GNU编译器在最高优化级别下编译的C版本。Java FFT性能比C慢20%到40%。这可能是由于与矩阵乘法相比，数组索引的使用更复杂且非顺序。Java版本的LFSR序列生成运行速度比C版本快30%。

前三个测试不需要计算内存分配。相比之下，红黑树排序测试需要大量使用内存分配来为插入到树中的键和值分配空间。在迭代之间，整棵树及其内容都会被释放，需要垃圾回收系统工作以回收未使用的内存。在此测试中，Java插入速度略快，检索速度略慢于C。似乎还存在对象大小依赖性。随着分配大小增加，较快的插入速度会退化为较差的速度。

Java有时更快有时更慢的事实表明：

- 硬件架构，例如缓存大小、指令流水线深度、浮点与整数算术逻辑单元的数量和吞吐量，都可能显著影响这些研究结果。
- 设计师应该测试应用程序内核，以真正了解什么能为应用程序带来最佳性能。另一方面，不应假设C代码始终是最好的。
- 即使重型计算在C中完成，偶发性计算也可能由Java处理。最终，更大的考虑因素可能是数据位于Java中还是原生侧。

总体而言，这些研究结果表明，Java性能与C相当——在Java预热之后。这为混合使用Java和C提供了许多选择。




本页故意留空。

# 3 Java 并行性

运行在多核机器上的计算解决方案会希望在可能时并发利用多个核心。Java 自 Java 1.0 起就为此提供了标准语言结构和库支持。然而，试图实现“简单”并行 for 循环的开发者会发现，Java 中不存在像 C 语言使用 OpenMP™ 29 那样的简单语法。OpenMP 通过利用 pragma 语句“扩展” C 语言，这些语句允许支持 OpenMP 的编译器将 for 循环工作负载分发到可用核心中。pragma 语句看起来像 C 注释。不支持 OpenMP 的编译器会在单个线程中正常编译 for 循环。

Java 规范请求（JSR）166 30 将简化 Java 8 中代码块的并行执行。JSR 不涉及并行循环。相反，它提供了允许各种集合自行并行化并将函数应用于其成员的更改。

Java 7 开发者有几种并行性替代方案。本研究比较了三种 Java 7 并行性替代方案的性能。本研究还比较了另外两种第三方开源替代方案的性能。

## 3.1 测试并行性的方法论

并行 for 循环的概念被用于设计以并行方式执行的简单工作负载。目标是确定 Java 能多高效地在可用 CPU 核心之间分发纯计算工作负载。在单个核心上需要一定时间的计算工作负载，理想情况下在四个核心上只需四分之一的时间。在现实中，将计算任务拆分为多个独立核心会有微小的时间惩罚。等待核心完成并汇总结果也有惩罚。出于这个原因，小工作负载可能不值得拆分。大工作负载可能只能渐近地接近理想收益。

设计了可变大小的工作负载，以便测量不同并行执行级别下完成工作所需的时间。工作可以在测试系统上内联执行，或分割为最多四个线程。工作负载如清单 3-1 所示。每个测试执行多次。每次迭代执行四个操作——循环递增、循环测试、除法和累加。

### 清单 3-1. 工作任务

```java
static double sumStartLength(int startIndex, int length){
double cum = 0;
final int endIndex = startIndex+length;
for (double i = startIndex+1; i<endIndex; i++){
cum += 1.0/i;
}
return cum;
}
```

以下各部分展示了这些测试的结果。在用于这些测试的 Linux 系统上，应用程序线程、管理线程和操作系统线程调度之间似乎存在不利交互，导致“线程抖动”和不规则的执行时间。图 4 至 6 提供了此方面的示例。

图 3-1 是一个示例，随着工作负载增加，会出现性能差的“尖峰”。图 3-2 是一个示例，显示随着线程增加整体性能有所提高，但随着工作负载增加，执行时间出现不规则波动。最后，图 3-3 显示一线程和两线程的执行时间按预期减少，但三线程时执行时间反而增加。四线程性能曲线也并不比两线程好多少。

测试了各种并发技术（在以下部分中描述）。抖动并不一致。有时一种在某个 Linux 版本下表现不佳的技术“受影响”，在不同版本的 Linux 内核下可能正常。最终，研究人员发现，获得一致行为的最佳方法是使用 Linux 实时优先级的轮转调度运行，即使总工作负载使 CPU 核心未完全繁忙。

### 不良“尖峰”并行性示例

![](img/81c9dc4f446215f3827ad5c523130d89_41_0.png)

### 图 3-1. 不良并行性行为示例 1

### 不良“异常”并行性示例

![](img/81c9dc4f446215f3827ad5c523130d89_42_0.png)

### 图 3-2. 不良并行性行为示例 2

### 不良“无收益”并行性示例

![](img/81c9dc4f446215f3827ad5c523130d89_42_1.png)

### 图 3-3. 不良并行性行为示例 3

## 3.2 Linux 实时调度下的“半载”并行性

### 3.2.1 使用定时器的并行性

java.util.Timer 和 java.util.TimerTask 可用于并发。这些自 Java 1.0 起即可用。清单 3-2 中的示例展示了一种使用 CountDownLatch 协调工作完成，将“for 循环”拆分到多个定时器线程的方法。示例：

- 使用与可用处理器数量相同数量的 Timers
- 创建用于等待所有线程完成的 CountDownLatch
- 声明在内部 Runnable 中引用的 final 外部循环变量，以便从不同线程访问该值
- 在每个内部线程完成时发出信号
- 让外部线程等待内部线程完成

#### 清单 3-2. 使用 Timer 和 CountDownLatch 的并行执行示例

```java
import java.util.Timer;
import java.util.TimerTask;
import java.util.concurrent.CountDownLatch;

class TimerExample {
    final int nThreads = Runtime.getRuntime().availableProcessors();
    private Timer[] timers;

    /*
     * Create the Timers
     */
    private void init(){
        timers = new Timer[nThreads];
        for (int n = 0; n < nThreads; ++n){
            timers[n] = new Timer("Timer"+n,true);
        }
    }

    void work() throws InterruptedException {
        int startIndex = 0;
        int loopLength = 1000;
        // this increment is not exactly correct, but ok for illustration
        final int increment = loopLength/nThreads;

        final CountDownLatch latch = new CountDownLatch(nThreads);
        for (int j = 0; j < nThreads; j++) {
            // Can't access the non-final field inside the inner class.
            final int _start = startIndex;

            timers[j].schedule(new TimerTask() {
                @Override
                public void run() {
                    doWorkFragment(_start, increment);
                    latch.countDown();
                }
            }, 0);
            startIndex += increment;
        }
        latch.await();
    }

    void doWorkFragment(int startIndex, int numberOfIterations) {
        // work done here
    }
}
```

该方法由于必须编码的细节而显得繁琐。示例中未显示的一个细节是，确保 CountDownLatch 的初始计数正确，即使存在可能阻止创建内部 Runnable 实例之一的运行时错误。

在示例中，每个要执行的工作片段都使用一个定时器线程。没有必要拥有与可用处理器数量相同数量的定时器线程。调用线程在等待工作线程完成时将处于空闲状态。如果主线程处理最后一个工作片段，避免调度和等待额外线程的开销，效率应该更高。因此，对于所需的并行度 N，只需使用 N-1 个定时器线程。然而，更高效的代码（未显示）也稍微复杂一些。

图 3-4 和图 3-5 分别使用 N-1 和 N 定时器策略绘制了执行时间与工作负载大小的关系图。这两者之间没有显著差异，除了 N 定时器图可以清楚地看到并行性的开销，表现为内联曲线和 1 线程曲线之间的分离。然而，除非对至少双向并行性感兴趣，否则不会使用任何一种方案。表 3-1 列出了其中一些交叉点。

抖动图显示在图 3-6 和图 3-7 中。存在微小但无关紧要的差异。

#### 使用 N-1 个定时器和 CountDownLatch 的并发

![](img/81c9dc4f446215f3827ad5c523130d89_45_0.png)

#### 图 3-4. 带有 CountDownLatch 和 N-1 个线程的 TimerTask




#### 使用 N 个定时器和 CountDownLatch 的并发

![](img/81c9dc4f446215f3827ad5c523130d89_46_0.png)

图 3-5. 带有 CountDownLatch 和 N 个线程的 TimerTask

#### 使用 N-1 个定时器和 CountDownLatch 的执行抖动

![](img/81c9dc4f446215f3827ad5c523130d89_46_1.png)

图 3-6. 基于 N-1 定时器并发的执行抖动

![](img/81c9dc4f446215f3827ad5c523130d89_47_0.png)

图 3-7. 基于 N 定时器并发的执行抖动

### 3.2.2 利用 ExecutorService 线程的并行

在多核之间分配工作的另一种选择是使用 java.util.concurrent.ExecutorService。与 java.util.Timer 相比，ExecutorService 使用起来稍微容易一些，因为 invokeAll() 方法提供了一种更简单的方式来启动并等待所有任务完成。示例见清单 3-3。还可以使用 submit() 方法单独提交工作片段，并使用 CountDownLatch 等待完成。经过测试，但发现其速度比使用 invokeAll() 方法要慢。

#### 清单 3-3. 使用 ExecutorService 的并行执行示例

```
import java.util.ArrayList;
import java.util.Collection;
import java.util.concurrent.BrokenBarrierException;
import java.util.concurrent.Callable;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

class ExecServiceExample {
    final int nThreads = Runtime.getRuntime().availableProcessors();
    final ExecutorService threads = Executors.newFixedThreadPool(nThreads);
    final Collection<Callable<Object>> tasks = new ArrayList<Callable<Object>>(nThreads);

    void work() throws InterruptedException, BrokenBarrierException {
        int startIndex = 0;
        int loopLength = 1000;
        // this increment is not exactly correct, but ok for illustration
        final int increment = loopLength/nThreads;
        tasks.clear();
        for (int j = 0; j < nThreads; j++) {
            // Can't access the non-final field inside the inner class.
            final int _start = startIndex;
            tasks.add(new Callable<Object>() {
                @Override
                public Object call() {
                    doWorkFragment(_start, increment);
                    return null;
                }
            });
            startIndex += increment;
        }
        threads.invokeAll(tasks);
    }

    void doWorkFragment(int startIndex, int numberOfIterations) {
        // work done here
    }
}
```

图 3-8 显示了使用 ExecutorService 结合 invokeAll() 的结果。图 3-9 显示了执行抖动。表 3-1 列出了归一化的执行时间。将其与基于定时器的并发进行比较表明，定时器的调度开销略小。两路、三路和四路并发线与基准线的交叉点代表了开销。

#### 使用 ExecutorService 及 .invokeAll() 的并发

![](img/81c9dc4f446215f3827ad5c523130d89_49_0.png)

图 3-8. 使用 ExecutorService 的并发

#### 使用 ExecutorService 及 .invokeAll() 的执行抖动

![](img/81c9dc4f446215f3827ad5c523130d89_49_1.png)

图 3-9. 使用 ExecutorService 的执行抖动

### 3.2.3 使用 Java 7 Fork/Join 的并行

Java 7 增加了对并行的支持，其与 Unix 中的 fork/join 指令有相似之处。然而，Unix 的 fork/join 会创建 Unix 进程，而 Java 的 fork/join 则不会。在 Java 7 中，fork/join 机制创建在 ForkJoinPool 上运行的轻量级任务。清单 3-4 展示了其工作原理。

ForkJoinPool 并行性能图如图 3-10 和图 3-11 所示。表 3-1 列出了归一化的执行时间。总体而言，其性能与 ExecutorService 大致相当，尽管开销略高，导致四线程线的执行时间稍长。然而，fork/join 机制提供了大量使用 ExecutorService 很难实现的灵活性。ForkJoinPool 在并行化 for 循环时可能有些大材小用，但它非常适合更复杂的“分治”计算算法。

关于 ForkJoinPool 的一点说明是，有些人发现它在多核机器上的扩展性不佳31。Doug Lea 已注意到该问题，并发布了超越 Java 7 实现的池扩展更新32。这些更新可作为 JSR-166y 获得。对该版本的 ForkJoinPool 进行了测试，但未发现对于仅有少数核心的并发能提供显著的性能改进。出于此原因，下面仅展示标准 Java 7 ForkJoinPool 的数据。

#### 清单 3-4. 使用 Java 7 Fork/Join 的并行执行示例

```
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.ForkJoinPool;
import java.util.concurrent.RecursiveAction;

class ForkJoinExample {
    int nThreads = Runtime.getRuntime().availableProcessors();
    ForkJoinPool forkJoinPool = new ForkJoinPool(nThreads);
    List<RecursiveAction> forks = new ArrayList<RecursiveAction>(nThreads);

    void work(){
        int startIndex = 0;
        int totalIterations = 1000;
        // this increment is not exactly correct, but ok for illustration
        final int increment = totalIterations/nThreads ;
        forkJoinPool.invoke(new RecursiveAction() {
            int baseIndex = 0;
            @Override
            protected void compute() {
                forks.clear();
                for (int j = 0; j < nThreads; j++) {
                    final int startIndex = baseIndex;
                    RecursiveAction subComputation = new RecursiveAction(){
                        @Override
                        protected void compute() {
                            doWorkFragment(startIndex, increment);
                        }
                    };
                    forks.add(subComputation);
                    baseIndex += increment;
                }
                invokeAll(forks);
            }});
    }

    void doWorkFragment(int startIndex, int numberOfIterations) {
        // work done here
    }
}
```

#### 使用 ForkJoinPool 的并发

![](img/81c9dc4f446215f3827ad5c523130d89_52_0.png)

图 3-10. 使用 ForkJoinPool 的并发

#### 使用 Fork/Join 的执行抖动

![](img/81c9dc4f446215f3827ad5c523130d89_52_1.png)

图 3-11. 使用 ForkJoinPool 并发的执行抖动

### 3.2.4 使用 Parallel Java 库的并行

Parallel Java (PJ) 库是作为一个纯 Java 库开发的，用于在单节点或多节点上进行并行编程。PJ 由罗切斯特理工学院的 Alan Kaminsky 和 Luke McOmber 开发。

PJ 提供了一系列类，简化了并行代码的语法和可读性。执行并行 for 循环的示例见清单 3-5。存在多种结构，与 OpenMP™ 中的概念相似。这些结构包括 ParallelTeam、ParallelRegions、ParallelSections、ParallelForLoops 和 ParallelIterations。有关它们的描述，请参阅 PJ 文档。性能如图 3-12 所示，抖动如图 3-13 所示。归一化执行时间列于表 3-1 中。在迄今描述的所有并发机制中，该机制的性能最佳。它还需要最少的代码行数。

#### 清单 3-5. 使用 Parallel Java 库的并行执行示例

```
import edu.rit.pj.IntegerForLoop;
import edu.rit.pj.ParallelRegion;
import edu.rit.pj.ParallelTeam;

class ParallelJavaExample {
    ParallelTeam parThreads =
        new ParallelTeam(Runtime.getRuntime().availableProcessors());
    int loopIndexBegin = 0;
    int loopIndexEnd = 99;
    void work() throws Exception {
        parThreads.execute(new ParallelRegion() {
            @Override
            public void run() throws Exception {
                execute(loopIndexBegin, loopIndexEnd, new IntegerForLoop() {
                    @Override
                    public void run(int first, int last) {
                        // work for a range of loop indexes done here
                    }
                });
            }
        });
    }
}
```

33 Kaminsky, Alan. “Parallel Java Library.” 罗切斯特理工学院。<http://www.cs.rit.edu/~ark/pj.shtml>





#### 使用 ParallelJava 的并发

![](img/81c9dc4f446215f3827ad5c523130d89_54_0.png)

图 3-12. 使用 Parallel Java 库的并发

#### 使用 ParallelJava 的执行抖动

![](img/81c9dc4f446215f3827ad5c523130d89_54_1.png)

图 3-13. 使用 Parallel Java 库的执行抖动

### 3.2.5 使用 Javolution 库的并行性

Javolution 库是一个为实时和嵌入式系统开发的开源库。它由 Jean-Marie Dautelle 开发，旨在提供确定性的执行时间。它提供了并发执行代码块的设施，以及便于与 C 语言交互的设施。它还提供了诸如 Maps 和 Lists 等 Java 结构，这些结构旨在最大限度地减少内存分配，从而减少垃圾回收器的中断。

使用 Parallel Java 的示例显示在清单 3-6 中。基准性能显示在图 3-14 中，抖动显示在图 3-15 中。归一化执行时间显示在表 3-1 中。在此测试中，Javolution 表现出最小的双向交叉点，因此比替代方法更适合并行化小工作负载。

#### 清单 3-6. 使用 Javolution 库的并行执行示例

```
import javolution.context.ConcurrentContext;
public class JavolutionExample {
 void work(final int nThreads, final int length) throws InterruptedException {
 // This increment may be off a little for
 // the last thread but is good enough for this example
 final int increment = length/nThreads;
 ConcurrentContext.enter();
 try {
 int baseIndex = 0;
 for (int j = 0; j < nThreads; j++) {
 final int startIndex = baseIndex;
 ConcurrentContext.execute(new Runnable(){
 @Override
 public void run() {
 doWorkFragment(startIndex, increment);
 });
 }
 baseIndex += increment;
 }
 }
 finally {
 ConcurrentContext.exit();
 }
 }
 void doWorkFragment(int startIndex, int numberOfIterations) {
 // work done here
 }
}
```

#### 使用 Javolution 的并发

![](img/81c9dc4f446215f3827ad5c523130d89_56_0.png)

图 3-14. 使用 Javolution 库的并发

#### 使用 Javolution 的执行抖动

![](img/81c9dc4f446215f3827ad5c523130d89_56_1.png)

图 3-15. 使用 Javolution 库的执行抖动

### 3.2.6 使用 OpenMP 的 C 并行性

为进行比较，图 3-16 和图 3-17 显示了 C 代码的性能和抖动。方法相同，即每隔一毫秒让出一毫秒时间，以大约半载运行，并将进程以 Linux 实时级别五十运行。有趣的是，无并发抖动比 Java 更大。双向、三向和四向并发抖动要小得多——C 约为 0.002 毫秒 (ms)，而 Java 约为 0.0325 毫秒。

![](img/81c9dc4f446215f3827ad5c523130d89_57_0.png)

图 3-16. 使用 OpenMP 的 C 并发

#### 使用 C/OpenMP 的半载执行抖动

![](img/81c9dc4f446215f3827ad5c523130d89_58_0.png)

图 3-17. C 和 OpenMP 的执行抖动

#### 表 3-1. “半载”下的归一化并行化时间比较

| 案例 | 2路交叉点 | 3路交叉点 | 4路交叉点 | 2路负载分割 | 3路负载分割 | 4路负载分割 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| N-1-Timer | 35,600 | 28,300 | 23,600 | 55% | 39% | 31% |
| N-Timer | 36,200 | 30,400 | 24,700 | 55% | 39% | 32% |
| ExecutorService | 34,400 | 35,000 | 27,700 | 54% | 40% | 34% |
| ForkJoinPool | 68,500 | 47,900 | 42,100 | 60% | 44% | 37% |
| ParallelJava | 28,600 | 23,500 | 21,200 | 53% | 38% | 30% |
| Javolution | 10,600 | 28,100 | 27,500 | 51% | 39% | 32% |
| C | 10,400 | 7,800 | 7,200 | 47% | 32% | 25% |

## 3.3 在“全载”下使用实时调度进行并行化

在上一节中，基准代码在大约每毫秒连续计算后显式让出 1 毫秒——结果大约为 50% 的负载。在本节中，计算任务以 100% 负载运行。为了帮助前面描述的线程抖动问题，Java 测试使用 Linux 实时优先级五十运行。

图 3-18 显示了所有技术的双向工作负载性能曲线。由于差异在图形上难以看清，图例按性能改进顺序列出了方法。分叉-合并池和执行器服务表现最差。Parallel Java 性能最好。

图 3-19 显示了三向负载分割的结果。同样，分叉-合并池和执行器服务表现最差，Parallel Java 最好。图 3-20 显示了四向负载分割。

没有一种 Java 并发计算技术在利用可用核心方面能比得上 C。

### 2路分割的执行时间

![](img/81c9dc4f446215f3827ad5c523130d89_59_0.png)

图 3-18. 实时优先级下双向负载分割的性能曲线

### 3路分割的执行时间

![](img/81c9dc4f446215f3827ad5c523130d89_60_0.png)

图 3-19. 实时优先级下三向负载分割的性能曲线

### 4路分割的执行时间

![](img/81c9dc4f446215f3827ad5c523130d89_60_1.png)

图 3-20. 实时优先级下四向负载分割的性能曲线

表 3-2 数值总结了研究结果。图 3-21 至图 3-23 显示执行抖动。比较 N 计时器和 N-1 计时器的性能显示结果不一。一种在双向并行性上表现更好，另一种在四向并行性上表现更好。

ExecutorService 的性能优于 ForkJoinPool，抖动更低。Parallel Java 始终表现出最佳的并行性，并且表现出良好的抖动行为。

将 C 与 Java 结果进行比较可以看出，最佳的双向 Java 并行负载分割比 C 差约 3%。在四向负载分割下，此差异增加到 4%。

### 表 3-2. 全载下的归一化并行化时间比较

| 案例 | 2路交叉点 | 3路交叉点 | 4路交叉点 | 2路负载分割 | 3路负载分割 | 4路负载分割 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| N-1-Timer | 39,500 | 28,600 | 29,500 | 56% | 40% | 35% |
| N-Timer | 43,900 | 29,400 | 27,500 | 57% | 40% | 31% |
| ExecutorService | 47,700 | 39,300 | 30,900 | 56% | 41% | 33% |
| ForkJoinPool | 79,300 | 54,200 | 46,200 | 62% | 46% | 36% |
| ParallelJava | 30,800 | 26,800 | 25,200 | 55% | 39% | 31% |
| Javolution | 40,000 | 32,500 | 30,300 | 56% | 40% | 32% |
| C | 13,000 | 10,400 | 9,100 | 52% | 35% | 27% |

### 2向工作负载的执行抖动

![](img/81c9dc4f446215f3827ad5c523130d89_62_0.png)

图 3-21. 全载下的 2向执行抖动

### 3向工作负载的执行抖动

![](img/81c9dc4f446215f3827ad5c523130d89_62_1.png)

图 3-22. 3-Way Execution Jitter at Full Loading (1 of 2)

![](img/81c9dc4f446215f3827ad5c523130d89_63_0.png)

### 图 3-23. 3-Way Execution Jitter at Full Loading (2 of 2)

## 3.4 数值计算中 Java 并行性总结

在四核 Linux 系统上进行了测试，以查看 Java 能多有效地并行化简单工作负载。Linux 可以使用默认调度运行应用程序，也可以使用实时优先级的实时调度运行应用程序。

测试了各种 Java 实用程序类，以查看它们在 50% 负载和 100% 负载下的表现。使用默认 Linux 调度时，出现了各种“线程抖动”情况，导致线程执行时间不稳定。在一种情况下，线程抖动很严重，以至于添加第三个或第四个核心没有带来计算收益。问题可能与测试反复“同时”启动多个工作负载且这些工作负载也同时完成的方式有关。但是，该研究没有资源调查这是否是问题的根源。请注意，C 版本的测试没有这个问题。

完全消除 Java 线程抖动的方法是使用 Linux 轮转调度在实时优先级下安排应用程序运行。

在 50% 负载下，C 四向负载分割能够实现“完美”的 25% 执行时间缩减。在 100% 负载下，这增加到 27%。最佳 Java 并行化方法效果低 4% 到 5%。

比较了五种 Java 并行性机制。三种标准机制是 Timer、ExecutorService 和 ForkJoinPool。两种第三方机制是使用 ParallelJava 库和 Javolution 库。ParallelJava 始终获得最佳吞吐量。Javolution 和基于 Timer 的方法总体性能居次。ForkJoinPool 始终获得最差吞吐量。




缺乏简化并行for循环迭代的语言特性会让具有传统计算背景的人感到沮丧。并行Java有做到这一点的最简洁方式。另一方面，此次调查非常狭窄地聚焦于基于for循环的数值计算。读者可能会认为其他方法中的某一种更适合其他类型的并发。

这里有一个关键教训。鉴于Java开发者可用的并发技术多种多样，开发者应该对其应用程序进行插桩，并比较并行化和非并行化版本的应用程序，以确保获得预期的行为。

此页故意留空。

# 4 Java调用原生代码

在混合使用Java和C时，设计师最可能会使用C进行“数值运算”以及执行需要低执行抖动的任务。Java可能会用于执行其他任务，例如日志记录、外部应用程序通信、节点间协调和数据持久化。创建了基准测试以更好地了解如何从Java最快地调用C，并评估各选项的相对难度。此处主要关注数组中的数值数据。本研究不尝试调查结构体或字符串的使用，尽管此处调查的大多数替代方案都支持这些。

Java提供了一个低级API，用于从Java调用C以及反之亦然。这就是Java本地接口（JNI）。直接使用JNI可能会很麻烦，因为访问数组参数可能需要多次JNI服务调用。但是，整数参数是直接传递的。

如果从C API开始，就必须修改方法签名以接受来自Java的直接调用。通常更简单的做法是编写一个代理，它接受Java调用，锁定任何Java数组（以便垃圾回收器不会移动数据），在需要时复制数组，然后调用实际的C函数。当C函数返回时，修改后的数组必须写回并解锁。

这是访问Java数据的最快方式，尽管很笨拙。JNI代理代码是必须针对目标机器和操作系统编译和链接的C代码。因此，通过JNI的调用不是平台无关的。

对于Java到C的调用，有更高级别的选项。大多数都有平台依赖性，尽管有一个选项针对一组重要的流行操作系统和目标硬件实现了平台无关性。

更高级别的选项通常隐藏JNI细节，并力求提供简单的Java接口和简单的C接口。它们通常作为开发者编译时操作静态构建本地代理类，或者通过即时构建“胶水”动态构建。四个这样的选项是Java Native Access（JNA）、BridJ、Simplified Wrapper and Interface Generator（SWIG）和HawtJNI。

来自JNA仓库站点的描述：

> “JNA使Java程序能够轻松访问本地共享库（Windows上的DLL），而无需编写除Java代码以外的任何内容——不需要JNI或本地代码。[...] 访问在运行时动态进行，无需代码生成。[...] Java调用看起来就像在本地代码中一样。[...] JNA库使用一个小的本地库存根来动态调用本地代码。开发者使用Java接口来描述目标本地库中的函数和结构体。[...] 虽然在某种程度上关注性能，但正确性和易用性优先。”

Bridj是一个库，它：

35 “Java Native Interface规范。” Oracle Java SE Documentation. <http://docs.oracle.com/javase/7/docs/technotes/guides/jni/spec/jniTOC.html> 36 “Java Native Access (JNA).” <https://github.com/twall/jna#readme> 37 “Bridj：让Java和Scala调用C、C++、Objective-C、C#...” <http://code.google.com/p/bridj/>

> "让你能够从Java调用C、C++和Objective-C库，就像在编写本地代码一样。它是JNA的一个较新替代方案。借助[工具]JNAeractor³⁸，它为C/C++代码提供清晰且无歧义的映射，以及用于操作指针、类、结构体、联合体等的非常直接且强类型的API。..."

使用JNAeractor，可以生成一个Java .jar文件，其中包含所有必要的预构建胶水逻辑，并可以将本地库内置其中，以便极其易于使用。使用Bridj，可以使用Java代码在本地内存中分配结构体，从而无需将Java数据转换为C数据及其相关开销。此外，Bridj会创建代理Java对象，当Java对象被回收时，这些对象会清理C端数据。因此，Bridj允许开发者利用Java垃圾回收器来保持C数据也得到正确的垃圾回收。JNAeractor生成的代码是纯Java代码，这意味着生成的Java代理类将在Bridj已运行的任何目标机器和操作系统上运行。

## SWIG:

> "是一种软件开发工具，用于连接用C和C++编写的程序与各种高级编程语言。SWIG用于不同类型的目标语言，包括常见的脚本语言，如Perl、PHP、Python、Tcl和Ruby[和Java]……SWIG通常用于解析C/C++接口，并生成上述目标语言调用C/C++代码所需的“胶水代码”。"

要生成此胶水代码，要求开发者编写一个SWIG特定的接口文件，以识别各种结构映射选项并识别要暴露的API。SWIG生成代理Java和C代码。C代码必须针对目标机器和操作系统进行编译和链接。

## 最后，HawtJNI:

> "HawtJNI是一个代码生成器，用于生成实现Java本地方法所需的JNI代码。它基于jnigen代码生成器，该生成器是SWT Tools项目的一部分，用于生成为Eclipse平台提供动力的所有JNI代码。"

HawtJNI允许开发者编写一个与目标C方法匹配的Java源类，并生成所需的JNI代理代码。对于喜欢Maven的人来说，它与Maven集成良好。

## 4.1 为Java到C调用生成桥接代码

每个桥接工具/库都有自己创建到C的桥接代码的方式。对于此处执行的实验，目标C代码显示在清单4-1和清单4-2中。为清晰起见，代码分两个清单显示。

### 清单 4-1. 带整数参数的C测试方法

```
int sfInt1 (int i1){
    return i1;
}

int sfInt2 (int i1, int i2){
    return i1;
}

int sfInt5 (int i1, int i2, int i3, int i4, int i5){
    return i1;
}

int sfInt10 (int i1, int i2, int i3, int i4, int i5, int i6, int i7, int i8, int i9, int i10){
    return i1;
}
```

### 清单 4-2. 带数组参数的C测试方法

```
// Access one value from the array
double saDouble1(const double a1[]){
    return a1[0];
}

// Access one value from one array. Ignore the second array
double saDouble2 (const double a1[], const double a2[], int n){
    return a1[0];
}

// Modify the contents of the second array, by copying from the first array
double saDouble2rw (const double a1[], double a2[], int n){
    for (i = 0; i<n; i++){
        a2[i] = a1[i];
    }
    return a1[0];
}
```

### 4.1.1 Java本地接口

JNI API和规范42是Java标准版文档的一部分。要直接使用JNI，开发者必须：

- 按照JNI约定重写目标方法签名，或
- 编写一个遵循JNI约定并调用所需C API的C代理类。

然后，此C代码被编译、链接，并作为特定于平台的本地库分发。

此处执行的测试的JNI代码显示在清单4-3和清单4-4中。JNI为所有方法调用添加两个参数，即JNIEnv和jclass参数。这些参数允许C代码回调到Java，以访问Java端的元数据和数据。

42 "Java Native Interface规范." Oracle Java SE Documentation, <http://docs.oracle.com/javase/7/docs/technotes/guides/jni/spec/jniTOC.html>




### 清单 4-3. 为带整数参数的测试方法手动创建的 JNI 代码

```
JNIEXPORT jint JNICALL Java_sfInt1
(JNIEnv * env, jclass cls, jint i1)
{
    return i1;
}

JNIEXPORT jint JNICALL Java_sfInt5
(JNIEnv * env, jclass cls, jint i1, jint i2, jint i3, jint i4, jint i5)
{
    return i1;
}

JNIEXPORT jint JNICALL Java_sfInt10
(JNIEnv * env, jclass cls, jint i1, jint i2, jint i3,
    jint i4, jint i5, jint i6, jint i7, jint i8, jint i9, jint i10)
{
    return i1;
}
```

### 清单 4-4. 为带数组参数的测试方法手动创建的 C JNI 代码

```
JNIEXPORT jdouble JNICALL Java_saDouble1
(JNIEnv * env, jclass cls, jdoubleArray _a1)
{
  jdouble firstElement;
  jdouble *a1 = (*env)->GetDoubleArrayElements(env, _a1, 0);
  firstElement = a1[0];
  (*env)->ReleaseDoubleArrayElements(env, _a1, a1, JNI_ABORT); //no changes, don't copy back
  return firstElement;
}

JNIEXPORT jdouble JNICALL Java_saDouble2
(JNIEnv * env, jclass cls, jdoubleArray _a1, jdoubleArray _a2, jint n)
{
  jdouble firstElement;
  jdouble *a1 = (*env)->GetDoubleArrayElements(env, _a1, 0);
  jdouble *a2 = (*env)->GetDoubleArrayElements(env, _a2, 0);
  firstElement = a1[0];
  (*env)->ReleaseDoubleArrayElements(env, _a2, a2, JNI_ABORT); //no changes, don't copy back
  (*env)->ReleaseDoubleArrayElements(env, _a1, a1, JNI_ABORT); //no changes, don't copy back
  return firstElement;
}

JNIEXPORT jdouble JNICALL Java_saDouble2rw
(JNIEnv * env, jclass cls, jdoubleArray _a1, jdoubleArray _a2, jint n)
{
  jdouble *a1 = (*env)->GetDoubleArrayElements(env, _a1, 0);
  jdouble *a2 = (*env)->GetDoubleArrayElements(env, _a2, 0);
  int i;
  for (i = 0; i<n; i++)
  {
    a2[i] = a1[i];
  }
  double firstElement = a1[0];
  (*env)->ReleaseDoubleArrayElements(env, _a2, a2, 0); // 0= copy back and free
  (*env)->ReleaseDoubleArrayElements(env, _a1, a1, JNI_ABORT); //no changes, don't copy back
  return firstElement;
}
```

### 4.1.2 Java 原生访问

Java 原生访问比 JNI 简单得多。开发者需要知道被调用 C 方法的方法签名，然后编写一个与 API 匹配的 Java 类。此处测试所用的匹配 Java 类如清单 4-5 所示。请注意，JNAerator™ 工具也可用于从 C .h 文件为 JNA 生成 Java 类。对于此处进行的 JNA 测试，该类是手动编写的。

定义此类后，它将在运行时由 JNA 库处理，以动态生成所需的本机粘合代码。开发者不需要构建和分发特定于平台的本机库。然而，这种平台独立性所付出的代价是速度，如下文所示。

### 清单 4-5. Java JNA 类

```
import com.sun.jna.Native;

public class WorkersJNA {
public static native int sfInt1 (int i1);

public static native int sfInt2 (int i1, int i2);

public static native int sfInt5 (int i1, int i2, int i3, int i4, int i5);

public static native int sfInt10 (int i1, int i2, int i3, int i4, int i5,
int i6, int i7, int i8, int i9, int i10);

public static native double saDouble1 (double[] a1);

public static native double saDouble2 (double[] a1, double[] a2, int n);

public static native double saDouble2rw (double[] a1, double[] a2, int n);

static {
String name="WorkersJNA";
try {
Native.register("WorkersJNA");
System.out.println("Native library "+name+" loaded ");
} catch (UnsatisfiedLinkError e) {
System.err.println(name+" native library failed to load. \\n" + e);
System.exit(1);
}
}
}
```

## 4.1.3 BridJ

除了 BridJ 和 JNA 之外，此处调查的桥接技术都要求开发者构建特定于平台的本机库。BridJ 试图通过拥有特定于平台的 BridJ 内部实现来避免开发者构建特定于平台的本机库，尽管用户 API 将是通用的。开发的代码在 BridJ 已支持的平台集合内将是平台独立的。

开发者可以手动或使用 JNAerator 工具[44]处理 C .h 文件，生成与目标 C API 匹配的 Java 类。BridJ 允许在 Java 端或本机端创建数组（或结构体）数据。可以分配本机数据并实例化 Java 代理对象，例如：

```
Pointer<Double> double1 = Pointer.allocateDoubles(n); (Java code)
```

当 Java 数组代理被垃圾回收时，相应的本机数据也将由 BridJ 释放。

使用本机分配时，有两种方式可以调用目标 C API。第一种是直接传递对象本身，例如：

```
saDouble1(double1)
```

44 将 JNAerator 与 BridJ 配合使用需要使用 "-runtime BridJ" 命令行选项。

第二种方式是传递数组的本机地址，例如：
saDouble1(double1.getPeer())

第一种方式要求 BridJ 运行时库回调到 Java 以获取本机数组的实际地址。在第二种方式中，对 getPeer() 的调用检索数组地址并直接传递，从而避免每次调用时额外回调。

清单 4-6 显示期望代理参数的 Java 类，而清单 4-7 显示接受本机数组地址的 Java 类。在两种情况下，开发者的 C 代码都是相同的。是 BridJ 使用了略有不同的运行时粘合代码。

可以使用 JNAerator 自动处理原始 C .h 文件并生成初始 Java API 类，尽管该类将使用代理数组参数。JNAerator 还可以方便地构建一个 Java .jar 文件，将多个内容打包到一个 .jar 文件中：

- C 本机库
- Java 代理类（使用代理数组）
- 所有必需的 BridJ 支持类。

### 清单 4-6. 带代理数组参数的 BridJ 代理类

```
import org.bridj.Bridj;
import org.bridj.CRuntime;
import org.bridj.Pointer;
import org.bridj.ann.Library;
import org.bridj.ann.Runtime;

@Library("Workers")
@Runtime(CRuntime.class)
public class WorkersLibrary {
    static {
        Bridj.register();
    }

    public static native int sfInt1(int i1);
    public static native int sfInt2(int i1, int i2);
    public static native int sfInt5(int i1, int i2, int i3, int i4, int i5);
    public static native int sfInt10(int i1, int i2, int i3, int i4, int i5,
                                     int i6, int i7, int i8, int i9, int i10);

    public static native double saDouble1(Pointer<Double> a1);
    public static native double saDouble2(Pointer<Double> a1, Pointer<Double> a2, int n);
    public static native double saDouble2rw(Pointer<Double> a1, Pointer<Double> a2, int n);
}
```

### 清单 4-7. 带数组地址的 BridJ 代理类

```
import org.bridj.Bridj;
import org.bridj.CRuntime;
import org.bridj.ann.Library;
import org.bridj.ann.Ptr;
import org.bridj.ann.Runtime;

@Library("Workers")
@Runtime(CRuntime.class)
public class WorkersBridJCAOptimized {
	static {
		Bridj.register();
	}

	public static native int sfInt1(int i1);
	public static native int sfInt2(int i1, int i2);
	public static native int sfInt5(int i1, int i2, int i3, int i4, int i5);
	public static native int sfInt10(int i1, int i2, int i3, int i4, int i5,
			int i6, int i7, int i8, int i9, int i10);

	public static native double saDouble1(@Ptr long a1);
	public static native double saDouble2(@Ptr long a1, @Ptr long a2, int n);
	public static native double saDouble2rw(@Ptr long a1, @Ptr long a2, int n);
}
```

### 4.1.4 简化包装器和接口生成器

SWIG 旨在从 C 和 C++ 代码开始，然后为潜在的多种不同语言生成接口和代理代码。为此，开发者编写一个单独的 SWIG 接口文件，以标识要公开的方法。示例如清单 4-8 和清单 4-9 所示。

使用 Java 时，数组可以在 Java 端或 C 端分配。当在 C 端时，SWIG 生成创建/销毁方法来创建数组。与 BridJ 不同，默认生成的代码在 Java 代理类被垃圾回收器回收时不会清理本机数组内存。SWIG 文档描述了简化此过程的方法，尽管它不如 BridJ 那么容易。开发者还必须将加载所需运行时的代码作为 SWIG .i 文件的一部分包含进去。

SWIG 非常强大。它允许开发者自定义其生成 C 代码的方式，以处理输入和输出上的不同数据类型。如果数组在 Java 端，则没有开箱即用的方式来指示数组是仅输入还是仅输出。





### 清单 4-8. 使用 Java 端数组的 SWIG 接口文件示例

```
%module WorkersJavaSWIG
%include "arrays_java.i"
%{
#include "Workers.h"
%}

%pragma(java) jniclasscode=%{
static {
    String name="WorkersJavaSWIGJNI";
    try {
        System.loadLibrary(name);
        System.out.println("Native library "+name+" loaded ");
    } catch (UnsatisfiedLinkError e) {
        System.err.println(name+" native library failed to load. \\n" + e);
        System.exit(1);
    }
}
%}

int sfInt1 (int i1);
int sfInt2 (int i1, int i2);
int sfInt5 (int i1, int i2, int i3, int i4, int i5);
int sfInt10 (int i1, int i2, int i3, int i4, int i5, int i6, int i7, int i8, int i9, int i10);
double sdDouble1 (const double a1[]);
double sdDouble2 (const double a1[], const double a2[], int n);
double sdDouble2rw (const double a1[], double a2[], int n);
```

### 清单 4-9. 使用 C 端数组的 SWIG 接口文件示例

```
%module WorkersCaSWIG
%include "arrays.i"
%array_class(double, DoubleArray);

%{
#include "Workers.h"
%}

%pragma(java) jniclasscode=%{
static {
    String name="WorkersCaSWIGJNI";
    try {
        System.loadLibrary(name);
        System.out.println("Native library "+name+" loaded ");
    } catch (UnsatisfiedLinkError e) {
        System.err.println(name+" native library failed to load. \\n" + e);
        System.exit(1);
    }
}
%}

int sfInt1 (int i1);
int sfInt2 (int i1, int i2);
int sfInt5 (int i1, int i2, int i3, int i4, int i5);
int sfInt10 (int i1, int i2, int i3, int i4, int i5, int i6, int i7, int i8, int i9, int i10);
double sdDouble1 (const double a1[]);
double sdDouble2 (const double a1[], const double a2[], int n);
double saDouble2rw (const double a1[], double a2[], int n);
```

### 4.1.5 HawtJNI

HawtJNI 提供了一种 Maven 友好的方式来创建平台相关的库和 C 代理类。HawtJNI 的优势之一是能够使用 Java 注释向 HawtJNI 代码生成器提供提示，用于映射结构体、标记指针类型、识别仅输入和仅输出参数等。清单 4-10 展示了这些注释的使用示例。

### 清单 4-10. 带注释的 HawtJNI Java API 示例

```
import static org.fusesource.hawtjni.runtime.ArgFlag.NO_OUT;
import org.fusesource.hawtjni.runtime.JniArg;
import org.fusesource.hawtjni.runtime.JniClass;
import org.fusesource.hawtjni.runtime.Library;

@JniClass
public class WorkersHawtJNI {
    public static native int sfInt1 (int i1);

    public static native int sfInt2 (int i1, int i2);

    public static native int sfInt5 (int i1, int i2, int i3, int i4, int i5);

    public static native int sfInt10 (int i1, int i2, int i3, int i4, int i5,
                                      int i6, int i7, int i8, int i9, int i10);

    public static native double saDouble1 (@JniArg(flags={NO_OUT}) double[] a1);

    public static native double saDouble2 @JniArg(flags={NO_OUT}) double[] a1,
                                                @JniArg(flags={NO_OUT}) double[] a2, int n);

    public static native double saDouble2rw (@JniArg(flags={NO_OUT}) double[] a1,
                                             double[] a2, int n);

    static {
        String name="WorkersHawt";
        Library LIBRARY = new Library(name, WorkersHawtJNI.class);
        try {
            LIBRARY.load();
            System.out.println("Native library "+name+" loaded ");
        } catch (UnsatisfiedLinkError e) {
            System.err.println(name+" native library failed to load. \\n" + e);
            System.exit(1);
        }
    }
}
```

## 4.2 测试结果

使用具有一个、两个、五个和十个整数参数以及一个和两个双精度数组的 C 方法来测试速度：

- 用于调用带整数参数的方法
- 用于调用带数组数据的方法
- 根据需要在 Java 端数据与 C 方法之间进行转换。

调用带整数参数的方法所花费的时间主要用于在堆栈上设置参数。调用带数组参数的方法所花费的时间包括访问并将 Java 数据转换为 C 数据的时间（如果数据是在 Java 端分配的）。大多数方法仅返回一个 double 值，但方法 saDouble2rw 还会将一个数组的内容复制到另一个数组。如果数据源于 Java 端，则必须将该数据复制并转换回 Java。

这里考察了七个测试用例，涵盖了各种 Java 到 C 的调用技术。这些用例列于表 4-1 中。BridJ 和 SWIG 测试用于测试原生分配和 Java 端分配。对于其他用例，数据位于 Java 端。由于从 Java 到 C 及反之移动、固定和/或转换数据需要时间，因此预期带原生数据的两个用例速度最快。

表中有一列指示哪些测试用例允许开发者控制数据是否为仅输入。从本质上讲，带原生数据的用例提供控制权，因为开发者的 C 代码完全控制哪些数组被读取和写入。对于 Java 数据，BridJ 数据代理让用户控制何时向原生端放置或从原生端获取数据。HawtJNI 具有 Java 注释，用于指示非输出和非输入。

### 表 4-1. Java 原生调用选项的数组聚焦比较

| 测试用例 | 数组数据位于 Java 端 | 数组数据为原生 | 方法支持仅输入数组参数 |
| :--- | :--- | :--- | :--- |
| JNI | √ | | √ |
| JNA | √ | | |
| BridJ-Ja (Java arrays) | √ | | √ |
| BridJ-Ca (Native arrays) | | √ | √ |
| SWIG-Ja (Java arrays) | √ | | 注释 1 |
| SWIG-Ca (Native arrays) | | √ | √ |
| HawtJNI | √ | | √ |

注释 1：SWIG 非常灵活，经过足够的工作可以允许手动实现仅输入或仅输出数组。它不开箱即用支持此功能。

图 4-1 显示了调用带简单整数参数的方法所花费的时间。如预期，随着参数数量增加，时间也会增加。手动 JNI 实现最快，而 JNA 实现最慢。调用带简单非数组参数的方法的下一种最快方式是 SWIG。BridJ 在参数较少时（四个或更少）非常快，但超过这个数量后会变慢。BridJ 仍在开发中，开发者计划将性能“拐点”扩展到十六个参数。此处使用的 BridJ 构建版本日期为 2012 年 7 月 18 日。

### 调用带简单参数的 C 方法

![](img/81c9dc4f446215f3827ad5c523130d89_77_0.png)

### 图 4-1. 调用带简单整数参数的原生方法

图 4-2 中的下一组计时用于调用带长度为 200 的仅输入双精度数组参数的方法。这些方法是清单 4-2 中的 `sdDouble1()` 和 `sdDouble2()`。如预期，最快的两个情况是数据原生分配的情况。

当数组数据位于 Java 端时，BridJ 具有最快的调用时间。SWIG 较慢，因为它假设数组既是输入也是输出。因此，即使不需要，它也会将数据转换回 Java。

在本测试中，当数组数据位于原生端时，BridJ 略胜于 SWIG。BridJ 代理是使用 `getPeer()` 方法指定的，以传递数组的原生地址，这是一种与 SWIG 使用的机制类似的机制。

图 4-3 中的单独比较对比了 BridJ 传递数组的两种方式。两种方法之间存在较大的速度差异，是否显著取决于方法体执行所需的时间。

### 调用带只读数组参数的 C 方法

![](img/81c9dc4f446215f3827ad5c523130d89_78_0.png)

### 图 4-2. 调用带数组参数的原生方法

### BridJ 传递原生引用选项的比较

![](img/81c9dc4f446215f3827ad5c523130d89_78_1.png)

### 图 4-3. BridJ 的 @Ptr 数组传递速度快

图 4-4 显示了最后一组计时。这些计时针对的是将一个数组复制到另一个数组并返回修改后数组的方法。所示时间包括将一个数组复制到另一个数组的额外工作以及将数据复制回 Java 的时间。JNA 等某些技术会自动完成此操作。对于其他技术，复制回操作是通过额外代码完成的。

![](img/81c9dc4f446215f3827ad5c523130d89_79_0.png)

### 图 4-4. 调用修改数组的原生方法

## 4.3 Java 调用 Java，C 调用 C

上一节介绍了从 Java 调用 C 的计时。可能会产生这样一个问题：Java 调用 Java 和 C 调用 C 的速度有多快？设计了一个简单的基准测试来衡量这一点。该基准测试的问题是，基于 Hotspot 的 Java 会内联简单的方法体。这使得设计一个简单的测试来比较两种调用时间变得困难。图 4-5 显示了结果。该图显示，Java 执行时间（由于预期的内联）大约是 C 执行时间的六分之一。这凸显了 Hotspot 一项优化的价值。





### 尝试比较 C-to-C 和 Java-to-Java 方法调用

![](img/81c9dc4f446215f3827ad5c523130d89_80_0.png)

### 图 4-5. C-to-C 和 Java-to-Java 调用时间

## 4.4 从 C 调用 Java

本节假设 Java 将用作在 C 中实现的计算方法的管理器和控制器。可能需要将主程序用 C 编写，并调用 Java 作为处理选定任务的“副驾驶”。开发者可以使用现有的 JNI 方法从 C 启动 JVM。他们也可以使用 JNI 从 C 调用 Java 代码。

有几个资源介绍如何编写 C 代码来执行低级 JNI，包括 Oracle 的 Invocation API 文档 45 和 IBM® developerWorks® 教程 46。然而，没有工具可以简化此过程（例如 BridJ 简化从 Java 调用 C 的方式）。编写了一个工具来帮助启动 JVM，并使用简单参数实例化静态公共 Java 方法。CShimToJava 47 工具已发布到公有领域，供他人受益。

## 4.5 从 Java 调用 C 的工具和库摘要

测试了五种带有相应库的工具，用于从 Java 调用 C；JNI、JNA、BridJ、SWIG 和 HawtJNI。

45 Oracle, 调用 API, < http://docs.oracle.com/javase/6/docs/technotes/guides/jni/spec/invocation.html >
46 IBM developerWorks, 使用 JNI 进行 Java 编程, < http://www.ibm.com/developerworks/java/tutorials/j-jni/section3.html >
47 C Shim To Java, < http://cshimtojava.sourceforge.net >

从 Java 调用 C 的最快方法是手动编写一个 JNI 代理类，该类接受 Java 调用并中介对 C 方法的调用。JNA 众所周知很慢，此处的发现也证实了这一点。HawtJNI 的性能优于 JNA，但不如 BridJ 和 SWIG。

BridJ 和 SWIG 总体上是最快的。BridJ 更快，并且在 BridJ 支持的平台范围内与平台无关。SWIG 更慢，且更难学习和使用，但可以生成可编译为任何具有 C 的平台的接口。然而，SWIG 具有很大的定制潜力，这意味着经过足够的工作，它最终可能比 BridJ 更快。

如果应用程序在 BridJ 支持的平台上开发，最佳策略可能是使用 JNAerator 生成基于 BridJ 的粘合代码。如果调用时间太慢且数据（无论是数组还是结构体）是本机的，则开发者可以修改 Java 代理以利用 BridJ 的 @Ptr 机制。

如果平台不受 BridJ 支持，则有两个选项。如果数据主要是数组数据，可以“机械地”使用 JNI，这能达到最终速度。如果涉及 C 结构体，则 SWIG 有助于处理这些结构体。

表 4-2 总结了这些技术的优缺点，以及调查人员对使用基于数组的数据的易用性评估。

### 表 4-2. 桥接工具比较

| | 优点 | 缺点 | 调查人员对易用性的排名（1 = 最容易） |
|---|---|---|---|
| Manual JNI | • 完全控制哪些数据是只读的，哪些是可读写的 | • 必须修改 C 方法参数以实现 JNI 约定，或必须手动编写代理类。<br>• JNI 代码必须为每个不同的目标平台和操作系统重新编译和链接。 | 4 |
| JNA | • 最易于使用<br>• 与平台无关的部署 | • 最慢 | 1 |
| BridJ | • 允许以本地方式分配数据。<br>• 利用现有的 .h 文件生成指向本机 API 的 Java 代理类。<br>• 在回收 Java 代理时清理本机数据。<br>• 各种测试中开箱即用的最快行为。 | • 生成代理 API 类的自动方式不会生成传递数组数据的最快方式<br>• 支持固定的一组操作系统和硬件平台 | 2 |
| SWIG | • 允许以本地方式分配数据。<br>• 除了 Java 之外，还可以为许多语言生成接口<br>• 非常快 | • 开箱即用不包括 C 侧内存清理。<br>• 需要单独的 SWIG 特有接口定义文件<br>• 生成的 C 代码必须为每个不同的目标平台和操作系统编译和链接。 | 5 |

本页故意留空。

# 5 Java、图形处理单元和 OpenCL™

GPU 为多种类型的计算提供了显著的速度优势。OpenCL⁴⁸ 提供了一种通用的方式，用于在各种硬件和操作系统平台上编程各种供应商的 GPU。API 版本 1.0、1.1 和 1.2 的规范可在 Khronos Group 的网站上找到。⁴⁹ GPU 的性能和可用性表明，GPU 不是可选项，而是高性能计算工具箱中不可或缺的一部分。

OpenCL 不是使用 GPU 的唯一方式，但它是关键方式。读者可能有兴趣调查 Aparapi⁵⁰ 和 Rootbeer⁵¹ 等项目，这些项目简化或消除了显式 GPU 内核创建和调用。这些项目在本研究中未经过测试或评估。本研究基于 OpenCL 的更传统用法。

有几个 Java 库提供对 OpenCL 的访问。有些只是实现 C OpenCL API，让 Java 开发者担心内存指针细节。其他库提供更大的抽象和更强的类型安全。表 5-1 和表 5-2 列出了四个 Java 替代方案。这些表简要总结了每个替代方案的关键方面。

几个替代方案使用 java.nio (NIO) 直接数据缓冲区来本地保存 OpenCL 内核的数组数据。NIO 在分配本机内存后不提供直接释放本机内存的方式。NIO 缓冲区的设计目的是当不再有对它们的引用时，垃圾回收器最终可以回收内存。然而，由于垃圾回收器倾向于等到 Java 堆大部分已满，并且本机内存不在堆上，因此垃圾回收器回收未引用的 NIO 缓冲区可能需要一段时间。

似乎有方法可以通过直接调用非公共 Java 类来解决 NIO 缓冲区释放问题⁵²。这些方法可能不适用于所有 Java 实现。如果 NIO 缓冲区存储是数组数据的唯一选项，那么最佳方法是一次分配所有所需的缓冲区，然后在应用程序生命周期内重复使用它们。无论如何，这都是一个好主意，可以减少内存碎片并尽量减少垃圾回收器的工作。

48 OpenCL 是 Apple, Inc. 的商标，由 Khronos Group 根据许可使用。
49 “OpenCL - 异构系统并行编程的开放标准。” <http://www.khronos.org/opencl/>
50 Aparapi 在运行时将 Java 字节码转换为 OpenCL 并在 GPU 上执行它。见 <http://code.google.com/p/aparapi/>.
51 Rootbeer 是一个图形处理单元 (GPU) 编译器，它分析标准 Java 字节码并生成基于 Compute Unified Device Architecture (CUDA) 的 GPU 代码。见 <https://github.com/pcpratts/rootbeer1/>.
52 有关解决无法释放 NIO 直接缓冲区的方法，请参见 <http://stackoverflow.com/questions/8462200/examples-of-forcing-freeing-of-native-memory-direct-bytebuffer-has-allocated-us>。

| 库 | 摘要 |
| :--- | :--- |
| **JOCL (jocl.org)** | * http://www.jocl.org/downloads/downloads.html<br>* OpenCL 1.1<br>* 通过直接由 JNI 支持的 org.jocl.CL 对象几乎逐字实现 C OpenCL 接口。<br>* 开发者必须像使用本机 OpenCL 一样检查错误返回代码。<br>* 开发者使用 java.nio 直接/本机缓冲区存储数组数据。然后 org.jocl.Pointer 对象包装 nio 缓冲区数据，并用于 OpenCL 的 API（例如传递给 clSetKernelArg() 方法）。<br>* 提供 Win 64、Win 32、Mac x86_64、Linux x86、Linux x86_64 的平台二进制文件。 |
| **Java OpenCL (jogamp.org)** | * http://jogamp.org/jocl/www/<br>* OpenCL 1.1<br>* 实现 OpenCL 的面向对象抽象，可能简化不熟悉 OpenCL 的开发者的使用。内核通过 com.jogamp.opencl.CLCommandQueue 类调用，使用的方法名称与 OpenCL 规范中略有不同。<br>* 检查 OpenCL 返回错误代码。调用由开发者在运行时编码和注册的 com.jogamp.opencl.CLErrorHandler。<br>* 有一个参数化的 com.jogamp.opencl.CLBuffer 对象，表示 OpenCL cl_mem 缓冲区。CLBuffer 可以基于任何 java.nio 缓冲区类型，如 ByteBuffer、DoubleBuffer 等。CLBuffer 可以将数据从间接 NIO 缓冲区移动到本机侧。它也可以使用直接 NIO 缓冲区。CLBuffer 可以被释放，但不会导致立即释放相关的本机内存，除非像 NIO 通常做的那样。<br>* 提供 android、Linux x64、Linux ARMv7、Linux i586、MacOS X、Solaris x64、Solaris 586、Windows x64、Windows i586 的平台相关版本。 |





## 表 5-2. 基于 Java 的 OpenCL 库，JavaCL 和 LWJGL

| 库 | 摘要 |
|---|---|
| JavaCL 和 OpenCL4Java (nativeLibs4Java) | * OpenCL 1.2<br>* JavaCL 是构建在 OpenCL4Java 之上的抽象层，包含与 OpenCL C API 紧密匹配的低级绑定。<br>* 内核执行通过 com.nativelibs4java.opencl.CLKernel 类处理。该类有多个 setArgs() 重载，以便传递标量值并使开发人员免受内存指针歧义的影响。<br>* 自动检查错误返回码并将其转换为 Java 异常<br>* 如果在 OpenCL 1.0 上运行，则添加线程安全<br>* 没有平台特定的 OpenCL 本地库，尽管 BridiJ 为 MacOS X (x86, x64, ppc)、Linux (x64, x86)、Solaris x86、Win (32, 64)、Android 提供了平台特定的本地库 |
| 轻量级 Java 游戏库 (LWJGL) | * http://www.lwjgl.org/<br>* OpenCL 1.2<br>* OpenCL 支持是面向小型 (J2ME) 设备游戏开发者的更大库的一部分。OpenCL 支持位于 org.lwjgl.opencl 包中。<br>* 通过 org.lwjgl.opencl.CLKernel 类设置内核参数。该类有多个 setArgs() 重载，以便传递标量值并使开发人员免受内存指针歧义的影响。入队内核通过 CL10、CL11、CL12 类中的一个完成。这些类实现了相应的 OpenCL 规范 1.0、1.1 和 1.2 的常量和方法。<br>* 开发人员必须像使用原生 OpenCL 一样检查错误返回码。<br>* 面向 Linux(x86, x64)、MacOS X(x86, x64)、Solaris (x86, x64)、Windows (32,64) 的平台相关 JNI 本地库 |

JavaCL，来自 nativeLibs4Java 项目，被选用于测试。JavaCL 有一个私有机制，根据 BridiJ 的功能按需分配和释放本地存储。BridiJ 提供与 C 结构体（而不仅仅是数组）进行接口的一般能力。这种能力可能使其非常适合在包含 GPU 以及其他类型本地访问的混合 Java-C 环境中使用。JavaCL 还会检查 OpenCL 返回错误状态，并在发生错误时将其转换为 Java 异常。这允许 Java 开发人员使用 try-catch 块，这可能更适合多作用域错误捕获。

有人担心将错误转换为异常等添加内容会对性能产生影响。设计了一项测试，以比较 Java（使用 JavaCL）和 C 使用各种数据大小为 FFT 调用内核的速率。由 Apple, Inc.33 开发的优化 FFT 内核用作 C 测试的基础。测试代码尽可能直接翻译为 Java 以用于 Java 测试。（转换后的代码作为发布到公共领域4的基准代码的一部分提供。）

FFT 处理可以分解为一系列处理阶段。每个阶段进一步分解为一组可以在数据子集上并行执行的转换。链中的步骤数量和每个处理子集的架构可以根据数据大小、数据是原地处理还是非原地处理、实部和虚部是在单独的数组中还是交错的等因素进行优化。Apple 的 C 代码生成并排序 OpenCL 内核代码。基于 C 和基于 Java 的测试生成相同的 OpenCL 内核并以相同的方式对其排序。FFT 内核的执行时间不应该有差异，但 Java 代码设置内核参数、计算内核工作组大小和入队内核执行的速率需要测试。

测试中的关键性能指标是每次 FFT 的设置时间和净 FFT 吞吐量。这些指标针对从 64 到 524,288 个复数点的数据大小进行了测量。对于每个数据大小，吞吐量分别在两种情况下进行了测量。在同步情况下，代码在每个 FFT 链末尾等待（通过调用 clFinish()）。在异步情况下，没有等待，所有数千次 FFT 迭代都尽可能快地入队。

图 5-1 比较了以千兆浮点运算每秒为单位的有效 FFT 吞吐量。Java 测试使用 JavaCL。在少数情况下，C 版本仅比 Java 版本快一点点。在 N=11 时，C 异步情况快 9%。在 N=16 时，C 同步情况快 2%。此图显示了 CPU 代码、GPU 吞吐量以及用于不同长度的 FFT 优化策略的综合效果。它无法提供差异原因的洞察。

在较大的数据大小下，总处理时间受 GPU 计算时间限制。在较小的数据大小下，总处理时间受为小数据长度入队许多 OpenCL 操作所需时间的限制。这在图 5-2 的同步情况下显示。对于小数据大小，使用 JavaCL 的 Java 在设置上花费的时间相对于总处理时间多了约 5%。

33 “OpenCL_FFT。” Mac 开发者库。<http://developer.apple.com/library/mac/#samplecode/OpenCL_FFT/Introduction/Intro.html>

## 基于 GPU 的 FFT

![](img/81c9dc4f446215f3827ad5c523130d89_88_0.png)

### 图 5-1. 基于 GPU 的 FFT 吞吐量

### 设置参数和入队时间占每次 FFT 时间的百分比

![](img/81c9dc4f446215f3827ad5c523130d89_88_1.png)

### 图 5-2. 设置时间占 FFT 时间的百分比

查看 FFT 内核的绝对同步设置和入队时间，生成了图 5-3 的图表。此图显示了为测试的每次迭代设置内核参数、计算工作组大小和入队内核链所需的时间。它显示，Java 比 C 每设置和入队一个内核大约多花 2 微秒。由于 Java OpenCL 代码必须调用本地/C 基础，这 2 微秒是 JavaCL 库层及其调用开销的开销。

这是最终比较。对于此 Linux 内核、此硬件和此 GPU，C 语言每秒大约只能入队 105,000 个内核。使用 Java，每秒大约只能入队 87,000 个内核。许多类型的问题只需要每秒几百个内核入队。

### 入队时间

![](img/81c9dc4f446215f3827ad5c523130d89_89_0.png)

### 图 5-3. 使用 JavaCL 的入队时间

# 6 多节点工作的 Java 框架

处理节点间通信的代码编写起来可能既繁琐又容易出错。有各种 Java 框架可用于计算集群以简化此过程。本节调查了其中几种框架并展示了性能结果。结果与消息传递接口（MPI）进行了比较，MPI 是高性能计算的“工作马”。

## 6.1 抽象层面比较网格计算框架的功能

出于本报告的目的，“网格计算”一词用于描述紧密耦合的计算节点共同处理问题的使用情况。无论是天气预报等大规模计算问题，还是较小规模的 HPEC 级问题，都需要序列化、缓冲、传输、验证交付、接收、重新缓冲和反序列化数据。在比较不同的计算网格框架时，在如何识别物理资产、如何管理消息和工作以及如何利用通信链接方面会存在差异。图 6-1 将这些描绘为比较领域。

![](img/81c9dc4f446215f3827ad5c523130d89_90_0.png)

图 6-1. 比较计算网格框架时的注意事项

物理资产是指框架如何提供关于节点处理器和其他硬件特性的信息。通常需要了解物理资产的功能，以充分利用集群。例如，特定节点可能不包含 GPU。这样的节点可能不会用于高性能计算，而是优先使用带有 GPU 的更快节点。实现者始终可以构建描述操作系统、CPU 和 GPU 环境的自定义结构，然后使用通信设施将其传达给其他节点。但是，如果框架已经收集并传播这些信息，并允许开发人员根据需要添加元数据，则可实现最大的开发人员生产力。




通信是指框架提供的用于在节点之间交换信息的机制和模型。在最低级别，这包括发送和接收字节序列的能力。其他注意事项包括：

- 是否支持同步发送/接收。同步通信允许数据直接“复制”到/从应用程序数据缓冲区，但要求发送方和接收方阻塞，直到通信完成。
- 是否支持异步发送/接收。在此情况下，发送方和接收方不等待，但必须进行额外的框架调用来测试通信状态。如果使用单独的通信线程，通常可以获得最大的灵活性，但此时还需要使用额外的队列和缓冲区。提供异步通信以及所需排队和缓冲的框架将为用户节省大量开发时间。
- 是否有灵活性来实现各种一对一、一对多、多对一发送/接收，或多对多通信
- 物理拓扑告诉应用程序节点如何互连，而链路构建允许应用程序指定节点和/或节点内进程在逻辑上如何互连的逻辑拓扑。支持逻辑拓扑构建的框架通常还提供数据缓冲，并自动处理点对点、一对多和多对一发送/接收的细节。这也可以大大提高生产力。
- 序列化是指应用程序数据、数组和结构如何转换为字节序列以进行传输。最简单的序列化是当框架可以确定结构的组织方式，从而自动完成此操作而无需开发人员进行特殊编码时。这在Java中是可能的，但在C中是不可能的（使用标准C语言机制）。
- 通信故障检测在最简单的形式中允许发送方检测到通信失败。在更复杂的框架中，故障可能会自动重试，或重新路由到另一个可用节点。
- 分布式数据和属性表允许开发人员插入和检索分发到集群中所有节点的键/值对。如果框架提供此功能，它将使开发人员免于编写代码来发送、排序、排序、同步和更新键/值对，同时避免此类代码中的陷阱和竞态条件。

作业/工作控制是指框架可能提供的用于以分布式方式并发执行代码的设施。这包括：

- 作业如何指定和调用。一般来说，每个作业都会包含一些元数据，用于标识作业名称或ID、输入是什么，并可能还包括输出是什么。一种形式是简单的远程方法调用，允许调用远程节点上的代码。方法参数被序列化，发送到远程节点，方法被激活，方法结果被序列化并返回给调用者。
- 协调/同步。更复杂的作业控制形式将提供一个本地队列，作业描述符（或作业对象）被放置在其中。本地队列上的作业随后被分发到其他节点并执行。框架设施可能允许设置条件，使得一个作业的启动可能需要其他作业的完成作为前提条件。
- 作业状态和监控。检查作业队列以确定有哪些工作待处理的能力可能允许数据限流和自适应作业分发。对于具有固定输入和输出速率的应用程序来说，这不那么重要，但对于处理负载可能取决于数据内容的应用程序来说，这非常有用。
- 作业失败检测。类似于通信故障检测，这可能只是指使用指示作业是正常完成还是异常完成的指示器来跟踪作业完成情况。更复杂的框架可能还会自动在不同节点上重试作业。
- 逻辑拓扑。由于框架使用某种工作抽象，逻辑拓扑是框架提供一种简单方式来指定一个作业的输出成为一个或多个作业的输入的地方。这里节省时间的地方在于，支持此功能的框架将自动配置工作单元之间所需的通信路径，使开发人员免于进行这种繁琐的编码。

前几段概述了分析框架的属性。另一个考虑因素是高级框架功能在多大程度上是手动或自动的，或者它们在多大程度上是静态或动态配置的。例如，拓扑可能由框架在运行时读取的配置文件静态描述，或者可能由应用程序作为应用程序初始化的一部分以编程方式指定，或者可能由框架根据应用程序和网络负载启发式确定。

## 6.2 五个Java计算网格框架

选择了五个Java框架。这些框架在工作、数据、计算网格和通信方面具有不同的模型。它们还代表了开源和商业产品。这些框架是：

- PJ
- Java Parallel Processing Framework54 (JPPF)
- GridGain55
- Storm56
- Akka57

此外，MPI58被选为性能基准。MPI经过多年开发，是高性能计算的事实上的主力。它对以太网和低延迟通信（如Infiniband59）上的基本集群通信具有优化支持。

- 54 Java 并行处理框架，< http://www.jppf.org >
- 55 GridGain，< http://www.gridgain.com >
- 56 Storm，< http://storm-project.net >
- 57 Akka，< http://akka.io >
- 58 MPI，< http://www.mcs.anl.gov/research/projects/mpi/index.htm >
- 59 Infiniband贸易协会 - < http://www.infiniband.org >

### 6.2.1 消息传递接口

MPI专注于多个节点之间的可靠消息传输。这些研究中使用了MPI 2.2。MPI程序从命令行启动，用户在其中指定应启动多少个进程副本。副本使用网格拓扑规范文件启动，该文件识别候选节点以及每个节点上可以启动多少个进程。从MPI的角度来看，所有节点都可以连接到所有其他节点。

相同的应用程序在所有节点上启动。MPI可执行文件与运行在每个节点上的守护进程或作业控制器通信，以在该节点上实例化应用程序副本。每个实例由一个唯一整数标识。这留给开发人员编写代码来检测ID并决定哪些ID应处理哪些任务以及它们应如何使用这些ID相互通信。支持同步和异步通信。开发人员必须编写任何必要的排队和缓冲。开发人员必须指定结构如何序列化，尽管MPI随后使用该编程规范按需进行序列化和反序列化。没有作业的概念。可以与不同上下文关联属性。存在用于跨多个节点同步进程流的设施。没有自动化行为来处理通信故障。有可用的商业和开源MPI实现。这里使用了OpenMPI 1.6.4。

### 6.2.2 并行Java

PJ是一个用于集群计算的全Java框架。PJ的许多部分与MPI有很多相似之处。PJ根据通用公共许可证（GPL）分发。分发包含一个与MPI非常相似的集群通信API。它还包括用于进程内多线程编程的功能，其概念与OpenMP类似，并在第3.2.4节中部分讨论。最后，PJ包括各种其他数值支持函数和实用程序，这些函数和实用程序在RIT使用。

PJ应用程序也从命令行启动。在一个节点上运行一个调度器进程，它与运行在其他节点上的安全外壳（SSH）守护进程通信，以在其他节点上启动所需数量的应用程序实例。详细的启动交互与MPI略有不同，但一旦所有应用程序实例都在运行，开发人员就必须处理MPI开发人员面临的许多与缓冲区和队列相关的相同设计问题。序列化比MPI稍微强大一些，因为由于Java对对象序列化的一般支持，Java对象可以以更少的工作进行序列化。

PJ设置和使用相当容易，尽管在交换大数据量时，该框架在维护节点之间的连接方面存在问题。这里使用了版本20120620。

### 6.2.3 Java并行处理框架

虽然MPI和PJ具有基于消息交换的集群通信基本设施，但JPPF具有不同的模型。在JPPF中，工作作为作业和任务分发。作业是一系列可以并行执行的任务。任务是一个Java对象，可以是Runnable、Callable或JPPFTask的子类。任务也可以被指定为对象上的特定方法，该对象带有JPPF注解JPPFRunnable。任务具有输入和结果，结果被序列化并在任务完成时可用。




与MPI和PJ不同，整个应用程序不会在每个节点上运行。相反，只有在选定的节点上需要时才运行任务。JPFP的网格模型是一个接受任务的大型队列。网格的拓扑结构不那么重要。尽管应用程序类可以安装在所有节点上，但JPFP可以在运行时动态序列化和部署这些类。这简化了开发，并使配置具有动态加入或离开集群的节点的弹性集群变得更加容易。

作业可以同步或异步提交。JPFP具有一定的容错能力，因为如果某个节点变得不可用，它将不会用于后续任务执行。此外，每个作业都有过期时间，可用于检测已分发但未能完成的工作。JPFP还使用心跳来检测节点故障，并可以自动将任务重新排队到与故障节点不同的节点上。

JPFP部署架构至少包含一个JPFP服务器和一个JPFP计算节点。节点从服务器获取工作，可能有多个节点连接到同一服务器。可能有多个相互连接的服务器，它们之间会分发工作。拓扑结构由配置文件配置，可以是预定义连接和自动发现连接的混合。预定义连接使用传输控制协议/互联网协议（TCP/IP）。自动发现连接使用用户数据报协议[UDP]组播。

当主应用程序运行时，它会与服务器建立连接，然后即可向网格提交工作。无论服务器和计算节点之间的连接关系如何，客户端都将整个网格视为一个简单的队列。作业从队列中使用几种可用的负载均衡算法之一进行分发。也可以编写自定义负载均衡算法。

JPFP在Apache 2许可证下作为开源软件提供。本调查中测试了版本3.3.4。

### 6.2.4 GridGain

GridGain是一款商业产品，由相同的主要开发人员基于早期的开源开发演变而来。它适用于三种不同类型的网格——计算网格、数据网格和MapReduce网格。本研究使用了计算网格版本。

GridGain是一个非常灵活的框架，允许将工作分发到抽象网格。网格的抽象程度比JPFP更高。网格节点彼此都是逻辑对等体，并具有在分发工作时可使用的属性。用户代码可以将属性附加到节点，尽管某些网格节点属性由系统自动添加，包括环境变量、JVM运行时属性以及操作系统名称/机器架构/版本。

节点属性还会根据超过50个指标动态更新，包括：
- 平均CPU负载
- 等待作业的平均数量
- 垃圾回收CPU负载
- 文件系统可用空间大小
- 内存使用指标
- 通信消息计数
- 可用CPU数量。

在GridGain中，任务包含作业。这与JPF相反，JPF中作业包含任务。任务是一个对象，可以作为几个预定义基类之一的子类创建。GridGain任务提交到整个网格或网格的子集。客户端应用程序可以使用节点属性来子选择候选节点，从而创建网格子集。

工作还可以作为调用使用Gridify注解编译的方法的副产品来提交。这对于开发和维护更复杂的应用程序非常有吸引力，因为方法调用易于编写和理解。框架接管了参数和返回值序列化以及分发到网格的复杂性。

之前的框架使用守护进程在各个节点上实例化应用程序或其工作进程。使用GridGain时，每个网络节点上运行一个GridGain实例。每个实例都参与网格并可以直接运行任务——不需要额外的操作系统（OS）进程。客户端代码可以作为某个节点的GridGain实例的一部分运行，或者GridGain实例可以作为客户端代码的一部分启动。客户端代码通过其本地GridGain实例访问整个网格。此外，可以在任何GridGain节点上运行客户端代码——每个客户端都可以调用在所有其他节点上执行的分布式服务。这对于容错计算非常有吸引力，因为不需要显式的主节点。用户代码可以检测当前活动主节点何时失败，然后可以在另一个已经活动的节点上承担这些职责。当然，此算法由用户决定。

GridGain可以将代码自动部署到任何需要它的节点。作业参数和返回结果会自动序列化。如果需要，用户可以编写自定义序列化器。有多种负载均衡类型可用，包括将节点实际CPU负载纳入分发算法的算法。工作分发算法也可以自定义。还可以自定义故障处理程序，尽管已经提供了处理程序，如果某个节点失败，它们会将工作重新提交到不同的节点。

GridGain是所有测试框架中最容易安装和使用的。作为商业产品，它还拥有最详尽的文档。测试使用了版本4.3.1e。

### 6.2.5 Storm

Storm专注于分布式流式计算。在此模型中，客户端工作被分解为几个相互连接的小型计算阶段。输入阶段称为“spouts”，其他阶段称为“bolts”。客户端应用程序实现为一个数据流网络，其中这些spouts和bolts在拓扑中互连，该拓扑作为小型应用程序的一部分提交。数据表示为n元组。n元组组件由可序列化的Java对象组成，可以简单也可以根据需要复杂。

spouts和bolts之间的I/O关系定义了一个拓扑，该拓扑由一个“启动”应用程序指定，该应用程序将拓扑提交给名为“Nimbus”的特殊框架守护进程。Nimbus随后与Storm计算节点守护进程（supervisors）通信，这些守护进程将根据需要实例化spouts和bolts。spouts和bolts作为带有相互套接字连接的新操作系统进程实例化。

Storm相对于其他调查框架的一个独特之处在于，该框架可以轻松创建相同spouts和bolts的多个实例以实现并行处理。定向到并行化bolt的流元组将自动在bolt实例之间“条带化”以分发负载。

Storm spouts和bolts可以编写为带有或不带有元组传送确认的形式。故障可能导致元组重新发送，但这是在用户代码检测到缺失确认时执行的。spouts和bolts不应保持任何状态，并应能够快速重启。

Storm仍处于开发生命周期的早期。存在一种假设，即在实例化并行化bolts时，所有处理节点的能力都相同。这留给开发人员编写专用调度程序，以处理对bolt实例进行更多感知处理器的分配。没有单一的工作队列可用于排队工作。任何独一无二的处理都必须作为响应发送到节点的“触发”元组来执行。

Storm是开源软件，在Eclipse Public License下提供。Storm相对较新，缺乏一些旧框架的“打磨”。Storm在JVM上运行，但使用Java和Clojure编写。它需要使用Apache Zookeeper60、ZeroMQ62和ZeroMQ的Java绑定，所有这些都必须单独安装和配置。测试使用了Storm版本0.8.2。

### 6.2.6 Akka

Akka提出了一种更先进的消息分发模型，称为actor61模型。使用MPI和PJ时，消息基于整数节点ID发送到计算元素。使用actors时，消息发送到以符号方式标识的代码对象。对actor的引用使用开发人员分配的符号标识符进行查找。该引用用于后续传递。与MPI和PJ的整数ID不同，actor的符号标识符不依赖于网格大小。无论actor位于发送进程本地还是远程，都使用该引用机制。这允许应用程序最初编写为若干个本地互通的actors，以后可以轻松地在不同节点上实例化。

消息发送是异步的。任何可序列化的Java对象（包括Java对象元组）都可以作为消息发送。Actors可以维护状态，并可根据需要更改其行为。与Storm不同，actors之间的I/O关系不会在单独的静态拓扑中捕获——每个发送者在发送消息时确定该消息的接收者。

Akka支持集群操作，但用户需要编写一些粘合代码来识别集群事件，例如节点加入或离开集群。Akka支持将消息分发到不同节点上的actor并行实例。框架提供了称为routers的预定义actors，它们对于将消息分发到actor并行实例非常有用。然而，使用这些比非router分发需要多一点的开发人员工作和理解。

60 Apache Zookeeper, < http://zookeeper.apache.org >

61 Carl Hewitt, Peter Bishop, and Richard Steiger. 1973. 用于人工智能的通用模块化ACTOR形式主义。载于第3届国际人工智能联合会议论文集（IJCAI'73）。Morgan Kaufmann Publishers Inc., 旧金山, CA, USA, 235-245





Akka 拥有多种类型的路由器，包括一种自适应负载均衡路由器，它使用运行时 CPU 指标来确定将消息路由到哪些工作节点。这些指标包括内存利用率、负载平均值、CPU 利用率，或这些指标的组合。测试使用了版本 2.1.2。

## 6.3 功能比较

上一部分对每个框架进行了介绍性描述。表 6-1 和表 6-2 比较了这些框架中对设计多节点计算应用程序的人员感兴趣的方面。

架构是指节点之间的关系。在某些框架中，存在主节点，例如，它可以启动其他节点或在 I/O 中承担特殊角色。节点和工作节点拓扑在应用程序运行期间可能是固定的，也可能支持计算节点的临时加入/退出。在后一种情况下，工作节点代码通常动态分布在可用的物理节点上。

分发模型是指是分发消息还是分发工作。当然，为了分发工作，框架需要移动数据，但消息传递的细节由框架处理。在 Storm 中，数据元组从 spouts 和 bolts 显式输出，但 spout 或 bolt 不知道元组的目标。目标已由提交给框架执行的拓扑标识。相比之下，在 Akka 中，发送 actor 明确标识将接收消息的 actor。

框架可能会或不会启动单独的 OS 进程来执行工作。GridGain 和 Akka 是唯二不这样做的框架。

负载均衡是指框架在可用节点之间分发工作的能力。简单算法会以轮询方式将负载分发到可用资源。更复杂的算法会考虑过去的执行时间，以预测当前分发决策的加载影响。其他算法还会考虑节点当前的 CPU 和内存负载。JPF、GridGain 和 Akka 都提供多种形式的负载均衡，以及用户提供的负载均衡算法的支持。

从节点故障中恢复是指框架是否能够促进从节点故障中恢复，而无需开发人员进行大量工作来检测并采取纠正措施。MPI 和 PJ 处于劣势，因为它们基于整数 ID 的进程标识使得在特定 ID 故障时难以轻松恢复，要求用户代码将工作重新分配到其他节点，过程较为复杂。

### 表 6-1. 框架功能比较（1/2）

| 功能 | MPI | PJ | JPF | GridGain | Storm | Akka |
|---|---|---|---|---|---|---|
| 使用的版本 | OpenMPI 1.6.4 | 20120620 | 3.3.4 | 4.3.1e | 0.8.2 | 2.1.2 |
| 架构 | 固定对等节点；固定网格 | 主/从；固定网格 | 主/从；动态拓扑 | 动态数量的节点对等体 | 动态数量的节点对等体 | 动态数量的节点对等体 |
| 分发模型 | 消息传递 | 消息传递 | 作业/任务提交 | 任务/作业提交；分布式远程函数和方法调用 | 带隐式消息目标的数据元组 | 带显式消息目标的 actor |
| 为“工作节点”启动 OS 进程 | 是 | 是 | 否 | 否 | 是 | 否 |
| 负载均衡 | 否 | 否 | 是 | 是 | 消息“条带化” | 是 |
| 从节点故障中恢复 | 否 | 否 | 是 | 是 | 是 | 是 |
| 节点间通信 | TCP/IP*; RDMA; 其他 | TCP/IP; UDP/IP | TCP/IP; UDP/IP | TCP/IP; UDP/IP | ZeroMQ^62 | TCP/IP; 可能使用 ZeroMQ |
| 序列化 | 由应用程序提供描述符 | 自动 | 自动 | 自动 | 自动 | 自动 |

节点间通信标识用于通信的关键协议。MPI 可以使用远程直接内存访问⁶³（RDMA）。RDMA 允许 MPI 利用网络接口卡的功能，使一个节点能够直接将信息放入另一个节点的内存中。ZeroMQ 是一种 API 和协议，用于促进基于消息的通信。

序列化是指需要获取客户端数据、数组和数据结构，并将其组装成用于传输的连续字节。在 MPI 中，数据结构必须由应用程序本身以声明方式提供。在 Java 中，数据是一个对象，如果遵循一些基本约定，可以自动序列化。

执行单元是指代码如何在多个节点上传输和执行。在 MPI 和 PJ 中，整个应用程序在每个节点上运行，由应用程序本身决定在每个节点上做什么。其他框架提供更细粒度的代码部分用于激活。JPF、GridGain 和 Storm 有能力在运行时将必要的代码传输到节点。

共享和分布式工作队列是指任何节点上的进程可以排队额外工作，这些工作不仅要执行，还要分发到网格节点。如果没有框架对此的支持，开发人员必须实现可以从任何节点读取/写入的队列、从队列中获取工作并将其分发到工作节点的代码，以及将结果发回发起工作请求的节点的代码。

跨节点的任务间或进程间同步是指存在机制，使得一个节点上的代码可以与另一个节点上的代码同步。一个示例是屏障，它要求多个代码到达某个点后，它们中的任何一个才能继续。

基于节点属性的工作分发是指任务或作业可以根据分配给节点的属性被“发送”到该节点。当节点具有需要用于完成工作的特殊 I/O 能力或计算能力时，这很有用。

基于数据属性的消息分发是指根据数据本身将数据发送到节点。例如，对于数据分析很有用，因为可以将某类数据的所有数据归约在同一节点上执行。

跨节点实现 fork/join 语义是指在一个节点上启动执行，在其他节点上启动（fork）多个代码部分的执行，然后当其他节点完成时，执行继续在原始节点（或仅在其他节点中的一个）上继续。直接的框架支持节省了开发人员的工作和错误。另一方面，虽然这对于某些类型的算法非常方便，但它仅对面向作业和任务的框架有意义。

节点间的共享同步数据允许多个节点在进行修改后仍对数据具有相同的视图。无论数据修改的顺序如何，来自不同节点的所有节点都看到相同的数据变更顺序。

### 表 6-2. 框架功能比较（2/2）

| 功能 | MPI | PJ | JPF | GridGain | Storm | Akka |
|---|---|---|---|---|---|---|
| 执行单元 | 整个复制的应用程序 | 整个复制的应用程序 | 可动态部署的单个作业和任务 | 可动态部署的单个作业和任务 | 可动态部署的单个代码 spout 和 bolt | 静态部署的 actor 对象 |
| 跨节点的共享和分布式工作队列 | 不适用 | 不适用 | 是 | 是 | 作为条带化消息的响应 | 是，但需要一些“粘合” |
| 基于节点属性的工作分发 | 不适用 | 不适用 | 否 | 是 | 不适用 | 几乎 - Akka 识别“节点角色”，但用户代码必须使用它们 |
| 基于数据属性的消息分发或数据分区 | 否；需要手动编码 | 否；需要手动编码 | 否；需要手动编码 | 是 | 是 | 几乎 - 可以使用自定义路由器实现 |
| 跨节点实现 fork/join 语义 | 不适用 | 不适用 | 是，使用 Fork/join 插件 | 是 | 不适用 | 不适用 |
| 节点间的共享同步数据 | 使用共享文件机制 | 否 | 是，使用 DataProvider | 是，提供多种机制 | 否 | 否 |
| 跨节点的任务间或进程间同步 | 是 | 否 | 否 | 是 | 否 | 否 |





这对五个JVM框架进行了快速概述。其中四个框架（JPF、GridGain、Storm和Akka）使开发人员摆脱了诸如序列化、缓冲和排队等低级消息“处理”工作。它们还具有用于负载均衡、并发和故障恢复的大量预构建功能。熟悉其中任何一个框架的人可能会觉得这些描述过于简单化。然而，目标是指导那些没有这些框架经验并需要初步了解其差异的人。

## 6.4 框架性能

通常预期，功能众多的框架性能不会像那些功能较少但更注重性能的较小框架那样出色。本节调查框架性能。它测量两个简单的指标——延迟和吞吐量。

使用简单的乒乓测试来测量延迟和吞吐量。为每个框架创建了同步和异步两个版本的测试。在同步测试中，节点A向节点B发送固定大小的消息并等待响应。收到来自节点A的消息后，节点B将相同大小的消息返回给节点A。此过程重复进行。在异步测试中，节点A向节点B发送多条消息但不等待响应。节点B在收到每条消息时立即响应。

异步测试要求第一个节点对数据进行排队，因为数据生成速度快于传输速度。因此，异步测试提供了关于框架排队和缓冲能力的数据。MPI和PJ不提供除底层通信软件堆栈可能包含的功能之外的排队和缓冲设施。因此，研究人员将轮询排队和缓冲作为MPI和PJ基准代码的一部分添加进去。其他框架不需要此功能。

每次实验运行交换固定数量的数据，长度从大约80字节到大约650千字节不等。使用MPI时，可以控制缓冲区大小，因为在C语言中可以直接控制正在发送的数据。使用Java时，数据包含在Java对象中。该对象在清单6-1中显示。序列化Java对象会向正在发送的内容添加描述性元数据，以便可以在远程节点安全地重建。因此，实际传输的字节数大于用户数据的大小。对于清单6-1中显示的对象，大小为182字节元数据加上36字节非数组字段加上数组数据的字节数。一些框架使用标准Java序列化，而其他框架则具有特定于框架的序列化器。一些框架允许用户创建更高效的序列化器。可能会有更多开销，因为对于像JPF这样的面向任务/作业的框架，除了用户数据外，还必须序列化作业/任务对象。

### 清单 6-1. 乒乓测试中使用的Java对象

```
public class RunInfo implements Serializable {
private static final long serialVersionUID = 9478L;
private int jobId;
public long creationTimeNanos;
public long remoteReceiptTimeNanos;
public long intervalNanos;
public long durationNanos; // unused but present
public long[] data;
}
```

在基准测试中，从第一个节点发送的消息会在框架调用发送数据之前标记纳秒时间。当第二个节点接收数据时，它会将纳秒接收时间添加到消息中并返回相同的消息。然后可以通过比较这两个时间来确定延迟。

关于服务器时钟的使用特别小心。机器上的纳秒时间通常相对于机器启动。毫秒时间通常作为绝对时间可用。可以仔细结合两者以获得可在机器之间比较的绝对纳秒时间。此外，标准时钟硬件在几分钟内可能会显著漂移。开发了校准软件，以在每次测试运行中测量相对服务器时间。使用的校准软件是JNodeToNodeClockSkew工具，该工具已发布64到公共领域。该技术能够在测试硬件上反复将服务器时钟差异解析为大约2微秒。

测试在由专用10千兆以太网交换机连接的4节点Intel Xeon E5620集群上进行。使用C和Java进行了测量“最佳”情况延迟的测试。最佳Java延迟使用JNodeToNodeClockSkew工具进行测量。最佳C延迟使用与JNodeToNodeClockSkew工具相同的算法进行测量，但使用MPI实现。表6-3比较了测量的端到端软件延迟。Java表现出额外的13毫秒延迟。虽然可能可以实现更快的Java测试，但这里的目标是有一个参考最小值，以便与Java网格框架延迟进行比较。

### 表 6-3. 测量的最佳情况延迟

| 语言 | 延迟 |
|---|---|
| Java (TCP sockets) | 33-41 µs |
| C (using MPI) | 20-27 µs |

图6-2使用框架提供的发送/接收API绘制了每个框架的单向延迟。可以看到，Java框架延迟在最佳情况之上有显著增加。Akka表现出最小的延迟。

64 穷人的计时与分析，< http://jtimeandprofile.sourceforge.net >

![](img/81c9dc4f446215f3827ad5c523130d89_103_0.png)

### 图 6-2. 10 GbE上的框架延迟比较

图6-3将同步激活率作为消息大小的函数进行绘制。消息大小是用户数据的大小。如预期，MPI实现了最高的消息速率。JPF的速率最低。最佳同步Java性能者Akka，对于小数据大小，比MPI慢大约11倍。对于大数据大小，Java序列化开销不那么显著，Akka的速率是MPI的70%。

图6-3还绘制了仅使用低级Java TCP套接字I/O实现的消息交换数量。此大小是字节中的真实消息长度，因为对于该曲线没有序列化。将此无开销原始字节计数曲线与序列化后的Java曲线进行比较可能看起来很奇怪。然而，目的是展示最终用户看到的各种选项的功能，最终用户对序列化开销几乎没有控制权，除非用户编写自己的序列化器。Java套接字I/O控制还表明，在这个同步乒乓测试中，Java本身并不是吞吐量的限制。Java框架性能较低可能是由两个因素共同造成的。一个因素是每个框架为实现其功能而执行的额外工作。第二个因素是I/O设计效率较低。

图6-4绘制了异步激活率。这些曲线应该高于其同步对应曲线，因为在之前的消息或任务激活完成之前，可以排队新消息或任务激活。同样，Akka具有最佳的Java速率，JPF具有最低速率。显示了两个MPI曲线。MPI-A1测试维护单个未完成的发送缓冲区。MPI-A4测试维护4个缓冲区，以轮询方式使用，以允许4个未完成的激活。

![](img/81c9dc4f446215f3827ad5c523130d89_104_0.png)

### 图 6-3. 10 GbE上的同步激活率

对于小消息，Akka的异步激活率比MPI慢四分之一和七分之一，具体取决于MPI曲线。然而，对于大数据大小，它快了30%和40%。这可能是由于测试中的结构差异造成的。在Akka中，actor只有在不忙于发送消息时才能响应传入消息。因此，有必要在单独的线程中实现Akka消息发送，以便actor可以异步处理传入消息。MPI实现维护固定数量的未完成发送，但在同一线程中处理发送和接收。

图6-5绘制了同步吞吐量，图6-6绘制了异步吞吐量。由于吞吐量只是激活率乘以数据大小，因此显示的相对性能与激活率曲线相同。





### 异步激活速率 (10 GbE)

![](img/81c9dc4f446215f3827ad5c523130d89_105_0.png)

图 6-4. 10 GbE 上的异步激活速率

### 同步吞吐量 (10 GbE)

![](img/81c9dc4f446215f3827ad5c523130d89_105_1.png)

图 6-5. 10 GbE 上的同步吞吐量

![](img/81c9dc4f446215f3827ad5c523130d89_106_0.png)

图 6-6. 10 GbE 上的异步吞吐量

## 6.5 Java 框架总结与观察

本研究的动机是希望更快速地开发复杂的高性能和 HPEC 应用程序，包括多节点应用程序。在本节中，我们考察了 5 个 Java 计算网格框架，以了解其功能、架构模型和预期性能。PJ3、JPF5、GridGain3、Storm38 和 Akka37 在 10 千兆以太网集群上进行了测试。这些框架具有不同的架构、部署模型、设置难易程度和使用难易程度。远程方法调用、分布式任务作业排队、多模式同步、actor 通信、数据流处理、负载分布和故障恢复都有不同的选项。GridGain 具有最多的内置功能，并且对于分布式方法调用来说最容易设置和使用，尽管它不是最快的。Akka 和 Storm 的 actor 和数据流模型对于某些类型的问题可能更“自然”。

预计性能将低于高性能社区的消息传递接口（MPI），因为几个 Java 框架提供的功能和灵活性大于 MPI，而这通常以较低的性能为代价。对于小消息大小，没有一个 Java 框架的性能可与 MPI 相比。Java 序列化开销增加了交换消息和调用远程方法的数据负载。如果数据大小只有几百字节长，那么需要更高性能的开发人员将希望编写自定义序列化程序以避免默认序列化开销。

然而，在数据量较大时，发现 Akka 和 Storm 有时会超过一个或两个 MPI 实现。这可能是由于测试代码的详细实现存在差异。由于 API 和交互模型存在显著差异，这些实现必然不同。如果情况如此，设计差异可能解释更好的 Java 性能，这一点具有重要意义。当设计差异成为关键因素时，性能问题的答案就不再仅仅是框架是 C 还是 Java 框架的问题。

此外，对于更复杂的应用程序，纯 MPI 性能可能具有误导性。如果需要高级排队和节点间通信功能，开发人员的代码将增加 MPI 的每消息开销。这将降低性能。

性能应用程序通常具有数值性能要求。某些类别的应用程序要求作业重复时间约为每秒 100 个作业。测试表明，大多数框架都可以轻松支持该速率。在每秒 1000 个作业时，三个 Java 框架可以支持中等数据大小的该速率。

关于语言和 JVM 功能，测试显示，Java 套接字 I/O 延迟（通过 java.io 包）在 10 千兆以太网上比 MPI 的 27 微秒延迟高出约 13 微秒。然而，JVM 套接字开销并不是框架延迟的主要部分，框架延迟远高于此。观察到的 Java 框架延迟范围从 236 到 1320 微秒。尽管我们无法分析原因，但必须假设较大的框架延迟是由于网格/数据模型、框架软件架构以及可能未优化的设计实现的某种组合造成的。例如，在 Storm 中，数据必须“包装”为元组。元组有助于过滤和数据分组，但识别和操作它们也会增加传输延迟。

本次调查未探讨多节点性能的其他方面。未来调查的因素包括：

- 网络负载 – 网格框架支持自动发现对等节点参与者和通信节点状态等功能所需的开销有多大
- 内存负载 – 框架运行时需要多少处理器内存
- 随节点数量增加的可扩展性 – 附加节点用于分布负载的有效性，以及繁忙应用程序如何保持节点繁忙
- 故障检测时间 – 检测失败节点的速度有多快，以便可以重新分配工作或重新路由消息。

# 7 编写高性能 Java 代码

本节介绍了编码实践，以帮助从 Java 应用程序中获得最佳性能。这些实践基于调查人员及其同行的经验。

## 7.1 尽量减少重复处理路径中的内存分配

前一节中描述的一个内存密集型测试发现，由于垃圾回收器活动，该测试存在 15% 的开销。其他测试显示，由于内存分配/释放，执行抖动增加。提高 Oracle Java 7 标准版 Java 性能的一个明确方法是尽量减少内存分配，尤其是在重复处理路径上。

垃圾回收是一项巨大的好处，但其便利性和透明性可能导致开发人员过度使用动态内存分配。垃圾回收器多年来一直是持续开发的重点，不仅由 Oracle/Sun 开发，也由其他 JVM 厂商开发。Oracle 的 Java 7 垃圾回收器 G1^65 是 Oracle/Sun 改进系列中的最新版本。

从积极方面来看，开发人员无需跟踪未使用的内存结构。从消极方面来看，垃圾回收器是一个额外的线程，必须定期运行以回收未使用结构的内存。扫描需要时间，这会影响主进程。从应用程序的角度来看，垃圾回收器运行的时间是不可预测的，这会导致执行抖动。

请注意，为在有限代码范围内使用而分配的简单数据结构可能不会导致额外的垃圾回收工作。如果在运行时确定对象实例化未在范围^66 外使用，则该对象可能分配在堆栈上。如果对象足够简单，甚至可能根本不会创建^67。在 Java 6 中，这种逃逸分析默认处于关闭状态，但在 Java 7 中默认启用。

## 7.2 预分配工作缓冲区和结构

对于非实时 Java，最好的做法是尽可能减少垃圾回收器的工作量。预分配工作缓冲区和结构有助于实现这一点。这包括用于允许单独线程同时移动数据和处理数据的双缓冲区。

由于预分配往往会“打破”对象封装，因此在 Java 代码中通常不这样做。根据对象哲学，对象管理其自身的工作结构分配，而不考虑重用，依赖托管内存机制进行清理。因此，“高性能”Java 编码必须例外地放弃这种设计做法，转而采用更高效的预分配做法。

## 7.3 对重复连接使用 StringBuilder

一些 Java 应用程序由于过度使用 String 类进行解析和连接而变慢。Java 字符串是不可变的。连接两个字符串意味着必须创建第三个字符串，并且必须从两个组成字符串中复制数据。

Java StringBuilder 类会在内部分配字符数组，并在需要时重新分配更大的数组。向现有实例追加内容只需使用对象内部数组中的预分配空间。StringBuilder 实例也可以重置为零长度并重复使用，从而避免内存分配开销和可能的额外垃圾回收工作。

最好在实例化时估计 StringBuilder 应该有多大，以减少内部数组的中间重新分配。请注意，StringBuffer 类类似，但提供线程同步的方法调用，可能会增加开销。

## 7.4 使用 SLF4J 以获得良好的日志性能和简单语法

意外对象分配的一个常见来源是调试语句。请考虑使用 Log4j^66 日志库的以下代码片段：

```
for (i = 0; i < 10000; i++){
    cum += i;
    log.debug("Iteration "+i+" cumulative = "+cum);
}
```

这种形式的调试方法接受一个参数，迫使开发人员进行连接以构建用于调试的适当信息。如果没有记录调试语句，连接就是浪费的工作。另一方面，使用 SLF4J^67 避免了连接。使用 SLF4J，现在可以这样写：

```
for (i = 0; i < 10000; i++){
    cum += i;
    log.debug("Iteration {} cumulative = {}",i, cum);
}
```

如果有许多针对未记录信息的调试语句，部署代码的时间节省可能非常显著。设计了一个简单实验来测量这一点。日志被禁用，并记录了 10,000 条语句，如上一段的代码片段所示。Log4j（带有连接）需要 3.5 ms，而 SLF4J 需要 1.3 ms。当然，如果启用了控制台日志，实际记录字符串的时间通常会淹没这些数字。

为完整起见，应提到还有另外两种日志选项可用：Apache Commons logging^68 和 Java 标准日志^69。对这些包的详细比较超出了本研究的范围。请注意，Apache Commons logging 也“遭受”调试方法只有一个参数的问题，迫使

66 <http://logging.apache.org/log4j/>
67 <http://www.slf4j.org/>
68 http://commons.apache.org/logging/
69 Java 标准日志是标准 J2SE 发行版的一部分，可以在 java.util.logging 包中找到。




开发者产生不必要的字符串拼接。Java 标准日志没有这个问题，但其方法参数使用起来更为别扭（作者认为）。这往往导致开发者不使用它。使用内置日志，等效代码如下所示：

```
for (i = 0; i<10000; i++){
    cum += i;
    log.log(Level.FINE, "Iteration {} cumulative = {}",
    new Object[]{i,cum});
}
```

这避免了字符串拼接，但需要创建一个对象数组，这仍然会导致低效。在禁用日志的情况下执行上述循环的时间为 2.5 ms。

SLF4J 的额外优势在于它是一个薄层，位于 Log4j、Java 日志或 Commons 日志之上。开发者可以使用便捷且性能良好的 API 进行编码，同时对底层日志基础设施进行“双重保险”。

## 7.5 尽量减少迭代器创建以减少抖动和垃圾回收器活动

java.util.Iterator 接口在 Java 的集合类中被广泛使用。然而，创建迭代器需要对象实例化和未来的垃圾回收。虽然开发者无法更改标准 Java 库的设计，但如果满足以下条件，开发者可能能够减少自己集合类的迭代器创建：

- 仅有一个线程会遍历集合。
- 集合内容在遍历过程中不会改变。

如果满足这些条件，则有多种方法可以减少迭代器实例化。一种方法是仅在集合内容发生变化时才让集合类实例化迭代器。迭代器实现可以在下次使用前重置迭代器。如果集合变化缓慢，这将减少创建的迭代器数量。

如果有多个线程访问集合，可以使用 java.lang.ThreadLocal 设施为每个线程创建一个迭代器。

最后，至少有一个库是为尽量减少迭代器实例化而开发的；Javolution[72]。关注抖动的开发者应查看 Javolution 的集合类是否合适。

## 7.6 考虑替代集合类

标准集合类基于对象。映射和排序列表需要处理适当对象类型的比较器。当键或列表内容为原始类型时，集合可以专门化以实现更快的插入、搜索和删除。已开发出替代集合类。读者应了解 Fastutil[7]、Apache commons primitives[4]、Guava[5]、Trove[6] 和 Apache commons collections[7]。还有其他库。

## 7.7 继承与 final 关键字的使用

在 Java 中调用子类方法是高效的。可能会觉得继承链越深，方法调用效率越低。事实并非如此。Java 方法查找涉及在内部表中进行单个索引查找。

方法查找和调用时间与继承深度无关，保持恒定。

我们预期并确认，使用“final”关键字会向运行时提供提示，表明对 final 方法的调用可以被优化。设计了一个测试来测量调用带有不同子类的父类方法的时间。该类在清单 7-1 中显示。

### 清单 7-1. 父类

```
public class Parent {
    static int sa;
    static final public int m4() { return sa; }
    static final public int m5(Parent p) { return p.a; }

    int a;
    public int m1() { return a; }
    public int m2() { return a; }
    final public int m3() { return a; }
}
```

在该类中，m1() 不是 final；m3() 是 final。测试代码实例化子类，但通过类型为 Parent 的引用调用方法——这样运行时无法判断非 final 类是否已被重写。在适当预热后，1 亿次 m1() 调用耗时 314 ms。相同次数的 m3() 调用耗时 100 ms——快了三倍。在高度递归且方法体较小的算法中，方法调用时间可能占总运行时间的很大一部分。从实验中可以概括如下：

使用“final”关键字标记父类中永远不会被重写的方法。

调用 final 静态方法 m4() 1 亿次非常快——5.3 ms。JVM 可能已将该方法内联。

不需要访问实例字段的类方法应标记为“static”，以节省潜在的速度。

- [7] 参见 fastutil，<http://fastutil.dsi.unimi.it/>
- [4] 参见 Apache commons primitives，<http://commons.apache.org/primitives/>
- [5] 参见 Guava，<https://code.google.com/p/guava-libraries/>
- [6] 参见 Trove，<http://trove.starlight-systems.com/>
- [7] 参见 Apache commons collections，<http://commons.apache.org/collections/>

## 7.8 如果 Java 侧数据反复传递给本机库，则避免分配

将 Java 数据转换为 C 库可原生访问的格式需要时间。如果存在一系列本机处理操作，最好使用 BridJ 或 SWIG 原生分配缓冲区空间，以避免这种转换时间。当然，这里有许多需要考虑的问题，例如哪些数据应原生分配，哪些应在 Java 中分配，哪些应重复，何时来回复制等。但这些都是特定于应用程序的考虑因素，必须具体处理。

## 7.9 如果需要加快应用程序启动，请使用延迟实例化和延迟初始化

如前一节所述，Java 的应用程序初始化通常比 C 更长。不同供应商有不同的加载加速方式，包括类预先（AOT）编译和缓存。开发者可以编写类，在类加载和实例化时执行最小状态初始化。这些可以推迟到首次使用类时，但这会增加首次执行的时间。即使是单例类的实例化也可以推迟到首次需要时。

## 7.10 缓存实例和类字段的只读引用

从方法中访问只读类和实例字段时，通常在方法中只检索一次，然后在方法的其余部分使用局部方法变量，这样更快。这也适用于内部类，其中对 final 变量的访问实际上是对匿名类实例变量的访问。

## 7.11 条件编译的替代方案

一种标准但使用不足的 Java 特性是使用断言。在 Java 中，断言是预期返回 true 的布尔表达式。该表达式甚至可以是返回布尔结果的函数调用。Java 断言默认处于禁用状态。如果禁用，断言条件永远不会实际求值。禁用时，断言对运行时影响非常小。

在 C 中，可以使用 C 宏有选择地使用开发时断言。但这需要重新编译以部署，从可执行代码中删除它们。在开发中使用 Java 断言可以帮助更早发现问题，并有助于提高开发效率。

> 在开发中使用 Java 断言，对部署的性能影响很小。

另一种有用的机制是使用 `static final` 布尔变量（设置为 false）来括起来可能仅用于开发的代码。如果变量用作 if-then 语句中的条件，编译器不会生成代码。

> 使用“static final boolean”变量来有条件地编译/省略仅用于开发的代码。

## 7.12 “预热”关键代码路径

运行在使用 JIT 编译器优化的 JVM 上的应用程序通常在一段时间后会变得更快。满意的迭代次数取决于代码细节，尤其是涉及嵌套循环和多层方法调用时。最好的做法是构建应用程序，允许单独预热关键代码路径，然后在一定数量的迭代后计时预热。

这对于“服务器”风格的应用程序效果很好，这类应用程序启动后等待外部事件触发处理或响应。这也适用于在应用程序完全“启动”之前需要达到一定吞吐量的应用程序。

## 7.13 共享中央处理器核心

这位调查员以痛苦的方式学到的一个教训是，完全加载的处理器具有不可预测性。如果应用程序运行多个计算密集型线程，很容易对可用核心提出过多要求。在一些早期的并行性测试中，四路负载分割的表现甚至不如三路负载分割，即使不以实时优先级运行。很可能不仅操作系统资源不足，垃圾回收器也资源不足。

可以采取两种方法。一种是为操作系统保留一个核心。另一种是故意在计算密集型任务中添加监控代码，这样如果计算运行时间过长，代码会故意让出时间给其他线程。

为操作系统保留整个核心并不能完全解决问题，因为这会导致垃圾回收器与剩余核心上的计算线程竞争。此外，操作系统很可能不需要整个核心的全部算力。这意味着计算密集型线程可能别无选择，只能实施第二种方案。

当然，通常涉及某种形式的 I/O，计算密集型任务通常由 I/O 分割。但值得牢记这个问题，因为除非应用程序经过插装以测量执行时间，并且在不同负载分割方案下进行比较，否则开发者可能无法意识到性能不如预期。




# 8 关于实时 Java 和安全关键 Java 的说明

本研究中的大部分工作是在 x86_64 硬件上使用 Oracle Java 7 Standard Edition 完成的。不同的 JVM 会有不同的性能。实时 JVM 实现了 JSR 1，“Java 实时规范”（RTSJ）78。该规范旨在“能够创建、验证、分析、执行和管理 Java 线程，其正确性条件包括时效性约束（也称为实时线程）。”

javax.realtime 包中大约有 70 个对象或接口新增内容。它们支持在不受垃圾回收器活动影响的内存作用域中分配对象。它们还提供创建和运行实时优先级线程的机制。这使得可以编写不会被垃圾回收器中断的代码。此外，虽然标准 Java 中的计时器和调度器实现提供了实时 Java 的“近似”计时实现，但实时操作系统提供了更精确的计时和调度。

还有供应商提供 JVM 环境，允许将最终 Java 代码精简为可烧录到 ROM 设备的形式。对于这些 JVM，重点在于可以生成可执行镜像的工具，这些镜像包含应用程序代码以及应用程序运行所需的最少量 Java 库对象。

实时 JVM 和可 ROM 化的 JVM 可以与本研究中使用的基于 Hotspot 的 JVM 具有可比的速度。但有些也可能慢得多。本研究未尝试表征此类 JVM 的性能。

速度降低的一个原因是，为了减少抖动，它们可能会减少或消除 JIT 编译。让 JIT“优化”运行中的代码会改变其执行时间。另一个原因是，它们还可能增加与内存分配相关的开销工作，以更可预测地检测未使用的结构并触发内存回收。确定性垃圾回收会产生行为可重复的更可预测的代码。

安全关键 Java79（SCJ）是一种“基于 RTSJ（JSR-1）的 J2ME™ 功能，包含认证安全关键系统（例如 DO-178B）所需的最小功能。”服务包括启动、并发、调度、同步、内存管理、计时器管理和中断处理。它采用基于区域的内存分配方案，而不是一个通用堆。区域形成一个由程序创建的作用域栈，并在超出作用域时可被回收。这些区域上没有运行垃圾回收器，因此减少了抖动。

一些早期的 SCJ 实现将 Java 转换为 C。这意味着代码无法从 JIT 优化中受益，并且可能比 Oracle Java 7 Standard Edition 运行得更慢。

RTSJ 和 SCJ JVM 供应商采用的方法会有所不同。尽管本研究未尝试表征此类系统的性能，但本次调查中使用的基准和方法应有助于表征此类平台。

78 参见“JSR 1：Java 实时规范”，2006 年 7 月，<http://jcp.org/en/jsr/detail?id=1>
79 参见“JSR 302：安全关键 Java™ 技术”，2011 年 1 月，<http://jcp.org/en/jsr/detail?id=302>

# 9 结论

本研究旨在表明 Java 7 Standard Edition 和 C 可以在混合高性能计算应用程序中混合使用。其动机是将计算密集度较低的工作卸载到 Java 中，因为在那里开发通常更快、更安全，并且存在复杂的基础设施和网格计算框架。

混合应用程序可能会使用 Java 进行通信、日志记录、资源调度等，并将重型计算留给基于 C 的代码。尽管如此，该研究仍探索了 Java 计算性能，以总体上熟悉 Java 性能。该研究比较了从 Java 调用本机 C 代码的几个库和方法。它收集了指标，显示 Java 侧或本机侧数据的选择如何限制调用率。它调查了第三方库，以便于本机内存分配和管理。它还测量了 Java 后台线程的开销。它使用针对 GPU 执行优化的 FFT 代码来比较 C 和 Java 对 GPU 的利用率。该研究还超出了单个节点的边界，调查了 5 个 Java 计算网格框架的特性和性能。最后，在附录中，展示了关于 Scala（一种在 JVM 上运行的现代简洁语言）和 Jython（一种适合在 JVM 上进行脚本编写的 Python 版本）的性能数据。

基于 Java 的计算调查表明，对于某些计算，Oracle Java 7 Standard Edition 与 GCC 编译的代码一样快。所有基准代码最初都是现有的 C 代码，后来被翻译成 Java。位操作和矩阵乘法在 Java 中更快。当分配并插入到树中的数据结构大小小于几百字节时，分配、操作和访问红黑树数据结构也更快。看来，对于小分配大小，动态内存分配的速度优于大分配大小。使用非优化的基数-2 内核执行 FFT 在 C 中更快。假设 Java 编译器和 JIT 运行时优化对小循环和简单数组索引处理得很好。FFT“蝴蝶运算”涉及多个数组索引及其复杂的索引序列。

并发计算调查表明，用于并行化“for 循环”计算的最快库和 API 是第三方库。Parallel Java 库提供了最佳性能，其次是 Javolution 库。它们在相同测试中比 C 的性能低 3% 到 5%。该调查还揭示，Java 线程调度与 Linux 默认调度之间可能存在不利交互，可以通过测量应用程序执行时间来检测。如果发生该问题，可以通过使用 Linux 轮询实时调度运行 Java 应用程序来缓解。

Java 开销调查表明，在没有垃圾回收器工作的情况下，计算和内存中结构操作没有可测量的 JVM 开销。另一方面，一个调制不当的、内存分配/释放密集型测试，每秒大约有七次垃圾回收器激活，导致计算吞吐量下降 15%。一般来说，设计良好且调制良好的应用程序会有远少的垃圾回收器激活，且垃圾回收器活动几乎不可察觉。

混合 Java-C 计算应用程序可能希望将图形处理单元（GPU）置于 Java 的控制之下。该调查比较了 Java 和 C 调用 GPU 的能力。数据使用 BridJ 在本机分配。使用 JavaCL 访问底层 OpenCL 服务，该服务提供对 GPU 函数的访问。Java 设置和排队 OpenCL 计算所需的时间比 C 的 10 微秒多出约 2 微秒。但这并未导致 GPU 吞吐量下降 20%，因为内核设置和排队与 GPU 执行并行进行。在 64 到 524,288 之间的大多数数据大小中，有效 GPU 吞吐量的差异不超过 2%。

关于调用本机库，调查表明，当使用本机数据时，SWIG 和 BridJ 的性能可以与手写 JNI（这是低级 Java 调用机制）相比。BridJ 支持许多平台，使分配和管理本机数据变得非常容易。这包括在 Java 代码不再引用本机数据时对其进行垃圾回收。SWIG 功能强大但更复杂，需要更多学习。但是，如果目标平台不是受支持的平台之一，SWIG 可能是次佳选择。

五个 Java 计算网格框架（MPI、JPFF、GridGain、Storm 和 Akka）在 10 千兆以太网集群上进行了测试。这些框架总体提供自动发现、自动故障转移、节点间数据同步、自动数据序列化、多节点工作队列、主动负载监控和自适应负载均衡等功能，可以节省大量开发人员时间。它们彼此之间以及与 MPI 进行了比较，MPI 是性能计算的主力。

由于具有更大的灵活性和功能，更复杂的框架预计性能不如 MPI。事实上，只有 MPI 和低级 Java 套接字 I/O 能够以每秒 10,000 次同步往返交换的速率处理小数据大小。另一方面，Akka 和 Storm 实现了每秒 10,000 次异步往返交换。对于要求较低的许多应用程序，也可以使用其他 Java 框架，例如 GridGain 和 JPFF。即使是提供增强灵活性和功能的 C 框架，预计性能也会比 MPI 差。

附录中还介绍了另外两项调查。一项调查研究了 Scala，因为有些人认为它可能是 Java 的继任者。由于更简洁，它对于嵌入式高性能计算可能很有吸引力，但前提是它能保留 Java 的吞吐量。在矩阵乘法和 FFT 方面，调查发现 for 循环需要实现为 while 循环，因为 Scala 的基于 for 的循环语句开销增加。

附录中介绍的第二项语言调查是使用 Jython 进行脚本编写。发现 Jython 的性能更接近 CPython，而不是 Java 或 C。调用本机库比 CPython 快，但在数值计算上较慢。发现 PyPy（一种更快的 Python 编译实现）在矩阵乘法上比 Java 慢三倍。

Java 和 JVM 可以成为高性能工具箱的一部分，适用于运行时间足够长以允许 Java 7 Hotspot 预热优化“启动”的应用程序。应通过预分配工作存储来尽量减少动态内存分配。本研究正文中还讨论了其他良好性能实践。

精心混合使用 Java 和 C 可以利用 Java 的生产力和代码安全性以及 C 的速度，构建性能良好并充分利用日益稀缺的开发资金和可用 Java 人才的解决方案。希望开发者会发现本报告及其发现有助于进行定量权衡，从而构建性能良好的混合应用程序。





此处开发的基准测试已作为开源代码发布于 http://icompbmks.sourceforge.net。系统性能分析需要易于使用的设施来对代码段进行计时并累积简单统计信息。此处为 C、Java 和 Python 开发的计时实用程序具有相似的 API，在这些研究中已被证明非常宝贵。它们已发布于 http://jtimeandprofile.sourceforge.net。最后，一个用于便于从 C 调用 Java 的工具已发布于 http://cshimtojava.sourceforge.net。

本页故意留空。

# 附录 A Scala

Scala 是一种相对较新的语言，最初于 2003 年发布。它可以在 Java 虚拟机 (JVM) 上运行，尽管它具有更强大、更简洁的语法。它保留了面向对象设计，但引入了函数式编程世界中的许多强大理念，以与面向对象设计共存。它具有严格的类型检查，但不需要许多让 Java 显得“臃肿”的类型声明。由于它在 JVM 上运行且简洁，因此产生了这样一个问题：它是否能保持足够的性能，从而被视为比 Java 更具吸引力的高性能工具箱补充。

Scala 可以在 JVM 上运行并轻松使用 Java 的库。大量工作致力于使在应用程序中混合 Java 和 Scala 集合类型及迭代器变得容易。Scala 具有强大功能、灵活性，以及定义类型感知运算符的能力，这些运算符有点像运算符重载。Scala 的强大功能是以增加一些语言复杂性为代价的，这需要比人们期望的更多学习。

然而，Scala 也非常简洁，同时不牺牲强类型检查。研究人员使用 Scala 的经验表明，相同的 Java 函数可以用大约四分之三的代码行数来编写。

Scala 的第一个实验是对第 2.8 节中描述的红黑树插入测试的实现。在 Scala 中，包括数字在内的一切都可以被视为对象。本报告中使用的红黑树算法基于泛型对象，这使得翻译到 Scala 变得容易。但该语言还有一项规定，允许在为原始类型而非对象实例化某些类时生成专用/更快的代码。这会创建泛型类（例如红黑树）的多个版本，但应该提供更好的性能。因此，Scala 的红黑树测试既在专用情况下运行，也在非专用情况下运行。

图 A-1 比较了四字节内容的 Java 插入和获取测试与 Scala 版本以及在红黑树和红黑节点的键上使用 @specialized 注解的 Scala 版本。未专用的 Scala 实现比 Java 版本稍慢，但仍比本报告前面记录的 C 版本快。专用版本比 Java 版本稍好。

## 红黑树测试中 Java 与 Scala 的比较

![](img/81c9dc4f446215f3827ad5c523130d89_121_0.png)

## 图 A-1. Java 和 Scala 红黑树插入和获取性能

矩阵乘法测试需要嵌套循环。这使其成为理解 Scala 循环性能的一个良好测试。Scala 的 for-comprehensions 实际上是高阶方法的“语法糖”。for-comprehension 是一种通用构造，可用于对多种类型进行迭代，并且还可以包含对迭代类型的过滤。这导致了一系列更复杂操作的非常紧凑的语法，但其副作用是简单的基于整数的顺序迭代不会被翻译为简单的字节码循环。

关于这个问题有很多讨论。80,81 截至 Scala 2.10.2，编译器仍然为基于整数的循环生成使用较慢 for-comprehension 的代码。然而，有一个针对 Scala 2.11 的 Scala 编译器扩展将执行所需的优化。82

图 A-2 比较了本报告正文中描述的 Java 矩阵乘法测试及其 Scala 对应版本。对于 Scala，一个测试使用了 for-comprehension，另一个测试将循环转换为 while-loop。可以看出，for-comprehension 在 N < 18 时性能较差。另一方面，基于 Scala while-loop 的实现与 Java 实现的性能几乎相同。

- 80 参见众多讨论中的两个：<http://stackoverflow.com/questions/6146182/how-to-optimize-for-comprehensions-and-loops-in-scala> 和 <https://groups.google.com/forum/#topic/scala-user/hq0TXLxVRJg>。
- 81 参见工单。<https://issues.scala-lang.org/browse/SI-1338>。
- 82 “ScalaCLPlugin”，<http://code.google.com/p/scalac/wiki/ScalaCLPlugin>

![](img/81c9dc4f446215f3827ad5c523130d89_122_0.png)

## 图 A-2. 比较 Java 和 Scala 的矩阵乘法

最后进行的测试是比较 Scala 在 FFT 上的速度与 Java 的速度。一个 FFT 版本使用 for-comprehension 实现，另一个使用 while loop 实现。图 A-3 显示了结果。Scala for-comprehension 迭代执行速度相当慢，仅为 Java 代码的 13% 到 34%。Scala while-loop 实现的执行速度与其 Java 对应版本相同，除了一个异常点之外。

## FFT 速度

![](img/81c9dc4f446215f3827ad5c523130d89_123_0.png)

## 图 A-3. Java 和 Scala FFT 的比较

基于这些测试，这位研究人员的观点是，只要使用 ScalaCL 插件来加速简单的基于整数的 for-comprehension 循环，Scala 就可以用于性能环境。许多性能代码依赖于根植于带有 for-loop 的旧 Fortran 代码的现有库和算法。手动将这些转换为 while-loop 将过于繁琐且容易出错。与 Java 相比，Scala 的简洁性对 JVM 是一大胜利。

# 附录 B JPython

Jython 是一种在 Java 虚拟机 (JVM) 上运行的 Python 实现。Python 自 20 世纪 80 年代以来就已存在。它在科学计算和性能计算社区中很受欢迎。由于部分缺乏类型检查，它的语法比 Java 更简洁。它具有垃圾回收机制。它支持面向对象，尽管开发人员需要管理更多的子类化机制。它使调用外部本机 C 库并基于本机库创建语言“扩展”变得容易。这使得 Python 作为一种用于绑定和排序本机函数的脚本语言变得易于使用。

CPython 是一种解释型 Python，与编译代码相比速度相对较慢。PyPy 是一种快速的 Python 实现，包含即时 (JIT) 编译器，在经过几次代码迭代后也会表现出加速行为。

产生了这样一个问题：本报告正文中使用的算法中，Python 的某些版本彼此之间以及与 Java 相比如何。目的是进行定量比较，以帮助做出实现权衡的设计人员。以下是一些“快速”的比较性能调查。

第一个比较是矩阵乘法测试的性能。Python 开发人员通常使用 NumPy 包。NumPy 在本机库中完成大部分工作，因此不能作为相对语言性能的合理指示。相反，该测试使用纯 Python 实现了与本报告正文中用于 C 和 Java 的相同的矩阵乘法代码。所有 Python 测试都使用 Python 的 array 包进行矩阵存储。所有测试在收集计时之前都会先预热代码。

结果在表 B-1 中总结，该表比较了吞吐量比率。原始吞吐量（以千兆浮点运算每秒为单位）在图 B-1 和图 B-2 中显示。Jython 在这项测试中表现出最慢的吞吐量，约为 CPython 吞吐量的 70%。PyPy 比 CPython 快得多，但比 Java 慢三倍。回顾本报告正文，预热后的 Java 在 Oracle Java 7 Standard Edition 上始终比 C 稍快。

## 表 B-1. Java、Jython、CPython 和 PyPy 的相对矩阵乘法性能

| 吞吐量比率 | 值 |
| :--- | :--- |
| CPython/Jython | 1.4 |
| PyPy/CPython | 120 |
| Java/PyPy | 3 |





## N×N 矩阵乘法

![](img/81c9dc4f446215f3827ad5c523130d89_125_0.png)

图 B-1. CPython 和 Jython 矩阵乘法（不含 NumPy）

## N×N 矩阵乘法

![](img/81c9dc4f446215f3827ad5c523130d89_125_1.png)

图 B-2. PyPy 和 Java 矩阵乘法（不含 NumPy）

矩阵乘法测试侧重于计算。第二个测试是报告正文中描述的红黑树测试的重复，但使用 Python 实现。这是一个非计算测试，用于内存分配和内存中结构构建。再次，对 Java、Jython、CPython 和 PyPy 实现进行了比较，以查看它们完成固定数量的插入和从红黑树中进行固定数量的获取操作的速度。

结果如图 B-3 和图 B-4 所示。Jython 和 CPython 性能相当。一个在插入上稍快，另一个在检索上稍快。PyPy 比 CPython 快约 14 倍。Java 最快。在检索方面，它比 PyPy 快约 3 倍；在插入简单整数内容方面，快约 6 倍。

## 红黑树测试中 Jython 与 CPython 的对比

![](img/81c9dc4f446215f3827ad5c523130d89_126_0.png)

图 B-3. CPython 和 Jython 红黑树测试

## 红黑树测试中 PyPy 与 Java 的对比

![](img/81c9dc4f446215f3827ad5c523130d89_127_0.png)

图 B-4. PyPy 和 Java 红黑树测试

## 从 Jython 和 CPython 调用本机库的时间

![](img/81c9dc4f446215f3827ad5c523130d89_127_1.png)

图 B-5. CPython 和 Jython 调用本机库方法的时间

测试结果如图 B-6 所示。对于少量参数，可以说时间在同一“量级”内。但是，随着参数数量增加，差异会变得越来越不成比例。原因可能是，在 CPython 扩展 API 中，所有参数都是对象，必须由本机粘合层以某种解释回调的方式访问。另一方面，使用 JNI 时，每个整数（或地址参数）直接传递，无需进一步回调。

对于许多应用程序，如果每秒只进行几千次调用，时间差异微不足道。对于某些应用程序，差异可能更为重要。

将这些调用时间与 CPython 调用 CPython 和 Jython 调用 Jython 的时间进行比较，可能有助于将其放在合适的视角下。在这里，Jython 快约两倍。

## 比较 CPython 对 CPython 和 Jython 对 Jython 的调用时间

![](img/81c9dc4f446215f3827ad5c523130d89_128_0.png)

图 B-6. CPython 和 Jython 调用时间

本页故意留空。

# 附录 C Java 中的数值计算库

这是在本研究过程中发现的用于数值计算的 Java 库和基准测试列表。这里列出它们，作为感兴趣人士的起点。其中一些库的性能在 http://ojalgo.org/performance_ejml.html 和 http://java.dzone.com/announcements/introduction-efficient-java 上进行了比较。还请注意，有一个用于评估 Java 线性代数库的工具，即 Java Matrix Benchmark (JMatBench)，位于 http://code.google.com/p/java-matrix-benchmark/。

## 表 C-1. Java 数值计算库（1/2）

| 名称 | 摘要 & URL |
| :--- | :--- |
| Apache Commons Math | • 数学和统计实用工具，包括线性回归、最小二乘拟合、根查找、求解线性方程、求解常微分方程等。<br>• http://commons.apache.org/math/apidocs/index.html |
| COLT | • 在 CRN 开发的高性能科学和技术计算库。线性代数、多维数组、统计、直方图、蒙特卡洛模拟等。<br>• http://acs.lbl.gov/software/colt/ |
| 高效 Java 矩阵库 (EJML) | • 用于操作稠密矩阵的线性代数库<br>• http://code.google.com/p/efficient-java-matrix-library/ |
| JAMA | • 线性代数<br>• http://math.nist.gov/javanumerics/jama/ |
| JAMPACK | • 线性代数<br>• ftp://math.nist.gov/pub/Jampack/Jampack/AboutJampack.html |
| jblas | • Java 的线性代数库；基于 BLAS 和 LAPACK；使用本机库<br>• http://jblas.org/ |

## 表 C-2. Java 数值计算库（2/2）

| 名称 | 摘要 & URL |
| :--- | :--- |
| JLAPACK | • 从 Fortran 源代码机器翻译的 BLAS 和 LAPACK<br>• http://icl.cs.utk.edu/f2j/ - 也是 f2j 翻译器的所在地，该翻译器将 Fortran 翻译为 Java |
| JScience | • 量度单位、坐标表示/变换、数学域、集合、环、向量空间、线性代数、符号操作和方程求解、物理常数和模型、货币转换等的操作与表示<br>• http://jscience.org/ |
| Java 的线性代数库 (la4j) | • 稀疏和稠密矩阵库<br>• http://code.google.com/p/la4j/ |
| Matrix-Toolkits-Java (MTJ) | • 矩阵数据结构、线性求解器、最小二乘法、特征值和奇异值分解<br>• 基于 BLAS 和 LAPACK 进行稠密和结构化稀疏计算，并基于 Templates 项目进行稀疏操作<br>• http://code.google.com/p/matrix-toolkits-java/ |
| ojAlgo | • 线性代数、线性规划、二次规划、混合整数规划、现代投资组合理论、随机数分布等<br>• http://ojalgo.org/ |
| 通用 Java 矩阵包 (UJMP) | • 稀疏和稠密矩阵，以及矩阵分解、逆、乘法、均值、相关性、标准差等线性代数计算<br>• http://sourceforge.net/projects/ujmp/ |

# 附录 D 测试框架的 CPU 加载

为第 6.4 节中介绍的同步和异步框架测试收集了中央处理器 (CPU) 加载数据。表 D-1 和 D-2 显示了这些数据。显示的百分比是两个节点之间的 CPU 加载总百分比。括号中的两个数字分别是每个节点的百分比。收集这些数据的目的是希望能提供一些关于运行框架的 CPU 时间“成本”的见解。

从研究结果中很难得出普遍结论。MPI 在同步和异步测试中对不同数据大小的加载情况非常相似。同步测试和异步测试之间的相似性可以这样解释：唯一的区别在于，异步版本的测试具有一个循环缓冲区系统，允许最多 4 个未完成的缓冲区在传输中。测试的大部分时间都花在传输或接收下一个（尽管延迟）缓冲区上。另一方面，Parallel Java 测试使用了相同的循环缓冲方案，但并未表现出一致的行为。

与 MPI 相比，Storm 在同步数据交换方面的 CPU 加载非常低。其负载在异步测试中大幅增加。

除了 JPPF，Java 框架在同步测试中使用的 CPU 比 MPI 少得多，但在异步测试中比 MPI 高。

研究结果在此呈现，以供将来参考。

## 表 D-1. 同步测试的处理器负载百分比

| 框架 | 88 | 8072 | 648072 |
| :--- | :--- | :--- | :--- |
| MPI | 51% (26/25) | 55% (31/24) | 51% (26/25) |
| PJ | 24% (12/12) | 29% (13/16) | 17% (7/10) |
| JPPF | 39% (26/13) | 77% (56/21) | 35% (12/23) |
| GridGain | 33% (21/12) | 24% (16/8) | 21% (11/10) |
| Storm | 18% (13/4) | 19% (13/6) | 22% (10/12) |
| Akka | 29% (13/16) | 27% (13/14) | 15% (10/12) |

* 100% = 1 个核心





## 表 D-2. 异步测试的处理器负载百分比

| Framework | 88 | 8072 | 648072 |
| :--- | :--- | :--- | :--- |
| MPI | 51% (25/26) | 49% (25/24) | 47% (24/23) |
| PJ | 78% (37/41) | 70% (32/38) | 31% (13/18) |
| JPPF | 66% (51/15) | 70% (51/19) | 73% (24/49) |
| GridGain | 77% (38/39) | 118% (48/46) | 72% (34/38) |
| Storm | 89% (46/43) | 134% (62/72) | 102% (83/22) |
| Akka | 94% (48/46) | 94% (48/46) | 74% (34/38) |

* 100% = 1 个核心

# 附录 E 缩写和首字母缩略词

- AOT 提前编译
- API 应用程序编程接口
- CPU 中央处理器
- FFT 快速傅里叶变换
- FFTW 快速傅里叶变换 West
- GPL 通用公共许可证
- GPU 图形处理器
- HPEC 高性能嵌入式计算
- I/O 输入/输出
- IP 互联网协议
- JIT 即时编译
- JNA Java 原生访问
- JNI Java 原生接口
- JPPF Java 并行处理框架
- JSR Java 规范请求
- JVM Java 虚拟机
- LFSR 线性反馈移位寄存器
- MPI 消息传递接口
- ms 毫秒
- ns 纳秒
- OS 操作系统
- PJ 并行 Java
- RDMA 远程直接内存访问
- ROM: 只读内存
- RTSJ: Java 实时规范
- SCJ: 安全关键 Java
- SSH: 安全外壳协议
- SWIG: 简化封装和接口生成器
- TCP: 传输控制协议
- UDP: 用户数据协议
- µs: 微秒

