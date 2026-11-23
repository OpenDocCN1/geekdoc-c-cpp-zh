

- map 577
- 构建 map 577
- 插入元素 578
- map 迭代器 580
- 查找元素 581
- 删除元素 582
- 节点 582
- map 示例：银行账户 583
- multimap 585
- multimap 示例：伙伴列表 586
- set 589
- set 示例：访问控制列表 589
- multiset 590
- 无序关联容器或哈希表 591
- 哈希函数 591
- unordered_map 593
- unordered_map 示例：电话簿 596
- unordered_multimap 597
- unordered_set/unordered_multiset 598
- 其他容器 598
- 标准 C 风格数组 598
- 字符串 599
- 流 600
- bitset 600
- bitset 基础 600
- 位运算符 601
- bitset 示例：表示有线电视频道 601
- 总结 605

## CHAPTER 18: MASTERING STANDARD LIBRARY ALGORITHMS 607
- 算法概览 608
- find 和 find_if 算法 608
- accumulate 算法 611
- 算法中的移动语义 612
- std::function 612
- Lambda 表达式 614
- 语法 614
- 泛型 Lambda 表达式 617
- Lambda 捕获表达式 618
- 作为返回类型的 Lambda 表达式 618
- 作为参数的 Lambda 表达式 619

- 标准库算法示例 619
- count_if 619
- generate 620

### 函数对象 620
- 算术函数对象 621
- 透明运算符函子 622
- 比较函数对象 622
- 逻辑函数对象 623
- 位函数对象 624
- 适配器函数对象 624
- 绑定器 624
- 否定器 626
- 调用成员函数 628
- 调用器 629
- 编写自定义函数对象 629

### 算法详解 630
- 迭代器 631
- 非修改序列算法 631
- 搜索算法 631
- 专用搜索器 633
- 比较算法 634
- 计数算法 636

### 修改序列算法 636
- transform 637
- copy 638
- move 640
- replace 641
- remove 641
- unique 643
- sample 643
- reverse 644
- shuffle 644

### 操作算法 644
- for_each 644
- for_each_n 646

### 交换与替换算法 646
- swap 646
- exchange 647

### 分区算法 647
### 排序算法 649
### 二分查找算法 649

- 集合算法 650
- 最小/最大算法 653
- 并行算法 655
- 数值处理算法 655
- inner_product 656
- iota 656
- gcd 和 lcm 656
- reduce 656
- transform_reduce 657
- 扫描算法 657
- 算法示例：审计选民登记 657
- 选民登记审计问题描述 658
- auditVoterRolls 函数 658
- getDuplicates 函数 659
- 测试 auditVoterRolls 函数 660
- 总结 661

## CHAPTER 19: STRING LOCALIZATION AND REGULAR EXPRESSIONS 663
- 本地化 663
- 字符串字面量本地化 664
- 宽字符 664
- 非西方字符集 665
- 转换 667
- 语言环境与 Facet 668
- 使用语言环境 668
- 字符分类 669
- 字符转换 670
- 使用 Facet 670

### 正则表达式 671
- ECMAScript 语法 672
- 锚点 673
- 通配符 673
- 分支 673
- 分组 673
- 重复 673
- 优先级 674
- 字符集匹配 674
- 单词边界 676
- 反向引用 677

- 先行断言 677
- 正则表达式与原始字符串字面量 677
- regex 库 678
- regex_match() 679
- regex_match() 示例 680
- regex_search() 682
- regex_search() 示例 683
- regex_iterator 683
- regex_iterator 示例 684
- regex_token_iterator 685
- regex_token_iterator 示例 685
- regex_replace() 687
- regex_replace() 示例 688
- 总结 690

## CHAPTER 20: ADDITIONAL LIBRARY UTILITIES 691
- 比率 691
- Chrono 库 694
- 持续时间 694
- 时钟 698
- 时间点 700
- 随机数生成 702
- 随机数引擎 703
- 随机数引擎适配器 705
- 预定义引擎和引擎适配器 705
- 生成随机数 706
- 随机数分布 708
- optional 711
- variant 712
- any 713
- 元组 714
- 分解元组 717
- 结构化绑定 717
- tie 717
- 连接 718
- 比较 718
- make_from_tuple 719
- apply 719
- 文件系统支持库 720
- 路径 720

- 目录项 721
- 辅助函数 721
- 目录遍历 722
- 总结 723

## PART IV: MASTERING ADVANCED FEATURES OF C++
## CHAPTER 21: CUSTOMIZING AND EXTENDING THE STANDARD LIBRARY 727
- 分配器 728
- 流迭代器 729
- 输出流迭代器 729
- 输入流迭代器 730
- 迭代器适配器 730
- 反向迭代器 730
- 插入迭代器 731
- 移动迭代器 733
- 扩展标准库 735
- 为何扩展标准库？735
- 编写标准库算法 735
- find_all() 735
- 迭代器特征 737
- 编写标准库容器 737
- 基础哈希映射 738
- 将 hash_map 设为标准库容器 747
- 关于分配器的说明 760
- 关于可逆容器的说明 760
- 将 hash_map 设为无序关联容器 760
- 关于顺序容器的说明 773
- 总结 773

## CHAPTER 22: ADVANCED TEMPLATES 775
- 关于模板参数的更多内容 776
- 关于模板类型参数的更多内容 776
- 模板模板参数简介 778
- 关于非类型模板参数的更多内容 780
- 类模板偏特化 782
- 使用重载模拟函数偏特化 786
- 模板递归 787
- N 维网格：第一次尝试 788
- 真正的 N 维网格 789

### 可变参数模板 792
- 类型安全的可变长度参数列表 792
- 可变数量的混入类 795
- 折叠表达式 796

### 元编程 797
- 编译时阶乘 798
- 循环展开 799
- 打印元组 800
- constexpr if 802
- 使用编译时整数序列进行折叠 803

### 类型特征 803
- 使用类型分类 805
- 使用类型关系 807
- 使用 enable_if 808
- 使用 constexpr if 简化 enable_if 构造 810
- 逻辑运算符特征 811
- 元编程总结 811
- 总结 812

## CHAPTER 23: MULTITHREADED PROGRAMMING WITH C++ 813
- 简介 814
- 竞态条件 815
- 撕裂 817
- 死锁 817
- 伪共享 818

### 线程 819
- 带函数指针的线程 819
- 带函数对象的线程 820
- 带 Lambda 的线程 822
- 带成员函数的线程 823
- 线程本地存储 823
- 取消线程 824
- 从线程获取结果 824
- 复制和重新抛出异常 824

### 原子操作库 827
- 原子类型示例 828
- 原子操作 830

### 互斥 831
- 互斥量类 831
- 非定时互斥量类 832
- 定时互斥量类 832

- 锁 833
- lock_guard 833
- unique_lock 834
- shared_lock 835
- 一次性获取多个锁 835
- scoped_lock 835
- std::call_once 836
- 使用互斥对象的示例 837
- 向流进行线程安全写入 837
- 使用定时锁 838
- 双重检查锁定 839
- 条件变量 840
- 假唤醒 841
- 使用条件变量 841
- Future 843
- std::promise 和 std::future 843
- std::packaged_task 844
- std::async 845
- 异常处理 846
- std::shared_future 847
- 示例：多线程日志类 848
- 线程池 853
- 线程设计与最佳实践 853
- 总结 855

## PART V: C++ SOFTWARE ENGINEERING
## CHAPTER 24: MAXIMIZING SOFTWARE ENGINEERING METHODS 859
- 对流程的需求 860
- 软件生命周期模型 861
- 瀑布模型 861
- 瀑布模型的优点 862
- 瀑布模型的缺点 862
- 刺身模型 863
- 螺旋模型 863
- 螺旋模型的优点 864
- 螺旋模型的缺点 866
- 敏捷 866
- 软件工程方法论 867
- 统一过程 867
- 理性统一过程 868

