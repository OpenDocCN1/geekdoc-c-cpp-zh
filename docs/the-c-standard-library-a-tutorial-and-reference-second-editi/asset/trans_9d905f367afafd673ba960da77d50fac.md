

- 针对桶 374, 430
- 针对容器 256, 410
- 针对双端队列 286
- 针对前向列表 304
- 针对列表 294
- 针对映射和多重映射 337
- 针对匹配结果 723
- 针对集合和多重集 321
- 针对字符串 684, 714
- 针对无序容器 369, 430
- 针对向量 276

## 百分比率单位
142

## cerr
745, 751

- 重定向 822

## <cerrno>
45

## <cfloat>
115, 116

## char

- 分类 891
- 输入 755
- 数值限制 116

## char*

- 输入 755
- char* 流 807
- freeze() 808
- str() 808

## char16_t
33, 852

- 数值限制 116

## char32_t
33, 852

- 数值限制 116

## 字符

- 分类 891
- 编码转换 897
- 集合 851
- 特性 689, 853

## char_traits
664, 749, 853

- assign() 854
- char_type 854
- compare() 689, 854
- copy() 854
- eof() 854
- eq() 689, 854
- eq_int_type() 854
- find() 689, 854
- int_type 854
- length() 854
- lt() 689, 854
- move() 854
- not_eof() 854
- off_type 854
- pos_type 854
- state_type 854
- to_char_type() 854
- to_int_type() 854

## char_type

- 针对 char_traits 854

## chi_squared_distribution
917, 923

## <chrono>
143, 153

## cin
745, 751

- 并发 752
- 重定向 822

## 类

- <, > 810
- enum class 32

## classic()

- 针对 locales 860, 868

## classic_table()

- 针对 ctype 方面 895

## clear()

- 针对容器 256, 260, 419
- 针对双端队列 287
- 针对前向列表 306
- 针对列表 295
- 针对映射和多重映射 340
- 针对集合和多重集 322
- 针对流 759, 797, 800
- 针对字符串 674, 705
- 针对无序容器 370, 371
- 针对向量 277

## <climits>
115, 116

## clock
143, 149

- 调整 151
- 当前时间 152
- 持续时间 149
- is_steady 149
- now() 149
- 周期 149
- rep 149
- time_point 149
- to_time_t() 153

## clock()
158

## clock_t
158

## clog
745

## close()

- 针对消息方面 905
- 针对流 798

## <cmath>
941

## cntrl

- 针对 ctype_base 894

## code()

- 针对异常 48

## <codecvt>
900

- codecvt 方面 897
- codecvt_base 898
  - 结果 898
- codecvt_mode 900
- codecvt_utf16 900
- codecvt_utf8 900
- codecvt_utf8_utf16 900

## collate 方面
904

## collate 语言环境类别
904

## collate 正则常量
733

## 集合
165

- 另见 容器
- 集合的集合 548

## combine()

- 针对 locales 866

## 命令行参数
37, 797

## 提交或回滚
248

## common_type 特性
124, 131

## 比较

- 字典序 548
- 范围 542

## compare()

- 针对 char_traits 689, 854
- 针对 collate 方面 904
- 针对字符串 698

## compare_exchange_strong()

- 针对原子操作 1016

## compare_exchange_weak()

- 针对原子操作 1016

## 比较函数

- 针对无序容器 366

## 比较运算符
138

## 比较

- 针对 shared_ptrs 92
- 针对容器 259
- 针对 pairs 67
- 针对 unique_ptrs 112

## 兼容性
9

## 复数
925

- +, -, *, /, 933, 938
- +=, -=, *=, /= 929, 933, 937
- <, <= 927, 933, 938
- ==, != 932, 939
- <, <=, >, >= 933
- >> 927, 933, 938
- abs() 931, 938
- acos() 935, 940
- acosh() 935, 940
- 和关联容器 932, 933
- arg() 931, 938
- asin() 935, 940
- asinh() 935, 940
- atan() 935, 940
- atanh() 935, 940
- conj() 929, 936
- 构造函数 929, 936
- cos() 935, 940
- cosh() 935, 940
- 示例 926
- exp() 935, 939
- 头文件 925
- imag() 931, 937
- 输入 927, 933, 938
- I/O 927, 933, 938
- log() 935, 940
- log10() 935, 940
- norm() 931, 938
- 输出 927, 933, 938
- polar() 929, 936
- pow() 935, 939
- proj() 929, 936
- real() 931, 937
- sin() 935, 940
- sinh() 935, 940
- sqrt() 935, 939
- tan() 935, 940
- tanh() 935, 940
- 类型转换 930
- value_type 935

## <complex>
925

## 复杂度
10

- 摊还 10

## 压缩空白符
582

## 并发
55, 945

- async() 946, 947, 974
- 原子操作 1012
- 条件变量 1003, 1009
- 数据竞争 982
- 死锁 992, 995
- 针对 shared_ptrs 96
- 针对队列 1006
- 针对流 56, 752
- future 947, 975
- 保证 56
- 半写入数据 985
- 高级接口 946
- 惰性求值 951
- 无锁编程 988
- lock_guard 989, 999
- 锁 989
- 低级接口 964
- 内存顺序 1016, 1020
- 互斥量 989
- 可能线程数 980
- 容器的并发 985
- 打包任务 977
- 轮询 954
- 承诺 969, 977
- 递归互斥量 993
- 语句重排 986
- 共享 future 976
- 共享状态 969, 973
- 投机执行 954
- 假唤醒 1004
- STL 56
- 同步 982
- this_thread 981
- 线程 964, 979
- 定时器 947, 981
- unique_lock 1000
- 非同步数据访问 984
- volatile 988, 998

## 条件特性
131

## 条件

- 在循环中 760

## 条件变量
1003, 1004, 1009

## condition_variable
1009

- 构造函数 1009
- 析构函数 1009
- native_handle() 1009
- notify_all() 1009
- notify_all_at_thread_exit() 1009
- notify_one() 1009
- 假唤醒 1004
- wait() 1009
- wait_for() 1009
- wait_until() 1009

## condition_variable
1004

- 另见 条件变量

## condition_variable_any
1003, 1004, 1009

## condition_variable_any
1011

- 另见 条件变量

## conj()

- 针对复数 929, 936

## connection_aborted
46

## connection_already_in_progress
46

## connection_refused
46

## connection_reset
46

## 常数复杂度
10

## 常量类型
127

## constexpr
26, 119

## const_iterator

- 针对容器 190, 260, 398
- 针对字符串 694

## const_local_iterator

- 针对无序容器 399

## const_mem_fun_ref_t
498

## const_mem_fun_t
498

## const_pointer

- 针对容器 260, 398
- 针对字符串 694

## const_pointer_cast()

- 针对 shared_ptrs 94

## const_reference

- 针对容器适配器 645
- 针对容器 260, 397
- 针对字符串 693
- 针对 vector<bool> 282

## const_reverse_iterator
449

- 针对容器 398
- 针对字符串 694

## construct()

- 针对分配器 1024

## 构造函数

- 别名 95
- 作为模板 36
- 针对优先队列 646, 647
- 针对 shared_ptrs 78, 93, 97
- 针对数组 263, 264
- 针对复数 929, 936
- 针对条件变量 1009
- 针对容器适配器 646
- 针对容器 255, 400, 430
- 针对双端队列 285
- 针对持续时间 147
- 针对前向列表 302
- 针对 future 975
- 针对列表 291, 292
- 针对 locales 866
- 针对映射 333
- 针对多重映射 333
- 针对多重集 316, 327
- 针对打包任务 977
- 针对 pairs 61
- 针对承诺 977
- 针对集合 316
- 针对字符串 687, 694, 695
- 针对线程 979
- 针对时间点 155
- 针对元组 69, 71
- 针对 unique_ptrs 111
- 针对无序容器 360
- 针对向量 272, 273
- 移动构造函数 21

## consume_header
900

## 容器
165, 167, 253, 631

- = 255, 258, 406
- ==, != 255, 404
- <, <=, >, >= 255, 404
- 适配器 188, 631
- allocator_type 430
- 和并发 985
- 数组 261
  - 另见 数组
- assign() 407
- at() 408
- back() 409
- begin() 189, 256, 410
- 桶接口 429
- C++98/C++03 示例 193
- 为元素调用成员函数 243, 491
- cbegin() 192, 256, 410
- cend() 192, 256, 410
- clear() 256, 260, 419
- 比较 259
- 并发 56
- const_iterator 190, 260, 398
- const_pointer 260, 398
- const_reference 260, 397
- const_reverse_iterator 398
- 构造函数 255, 400, 430
- count() 404
- crbegin() 214, 411
- crend() 214, 411
- C 风格数组 386
- data() 409
- 双端队列 283
  - 另见 双端队列
- 析构函数 255, 400, 403
- difference_type 260, 398
- 元素访问 259
- 元素要求 244
- emplace() 412, 414
- emplace_back() 415
- emplace_front() 415
- emplace_hint() 414
- empty() 255, 258, 403
- end() 189, 256, 410
- equal_range() 406
- erase() 417, 418
- find() 405
- 前向列表 300
  - 另见 前向列表
- front() 409
- get_allocator() 430
- 初始化 254
- 初始化列表 256
- insert() 411, 413, 416, 417
- 内部类型 260
- 迭代器 190
- 迭代器 260, 398
- 迭代器类别 410
- key_type 398
- 列表 290
  - 另见 列表
- lower_bound() 405
- 映射 331
  - 另见 映射
- mapped_type 399
- max_size() 255, 258, 403
- 成员 254, 397
- 移动语义 257, 258
- 多重映射 331
  - 另见 多重映射
- 多重集 314
  - 另见 多重集
- 容器的集合 548
- 概述 392
- 性能 394
- 指针 260, 398
- pop_back() 419
- pop_front() 419
- 打印元素 216
- push_back() 415
- push_front() 414
- rbegin() 214, 411
- 引用 260, 397
- 作为元素的引用 132, 391
- 引用语义 245, 388
- rend() 214, 411
- 要求 254
- reserve() 428
- resize() 420
- reverse_iterator 398
- 集合 314
  - 另见 集合
- shrink_to_fit() 428
- size() 255, 258, 403
- 大小操作 258
- size_type 260, 398
- swap() 250, 255, 258, 407
- 术语 168
- 类型 397

## 无序容器
355

- 另见 unordered_map
- 另见 unordered_multimap
- 另见 unordered_multiset
- 另见 unordered_set

- upper_bound() 405
- user_defined 385
- 值语义 245
- value_type 260, 397
- 向量 270
  - 另见 向量
- 何时使用哪个 392

## 容器适配器

- ==, != 649
- <, <=, >, >= 649
- const_reference 645
- 构造函数 646
- container_type 645
- empty() 647
- empty 647
- front() 648
- pop() 648
- push() 647
- reference 645
- size() 647
- size_type 645
- swap() 649
- top() 648
- value_type 645

## container_type

- 针对容器适配器 645

## 转换

- 绝对值到相对值 516, 628
- 字符编码之间 897
- 相对值到绝对值 516, 627

## copy()

- 算法 557
- 算法实现 454
- 针对 char_traits 854
- 针对字符串 669, 700

## 可复制
244

## 复制并修改元素
563

## 复制并替换元素
573

## copy_backward()

- 算法 557

