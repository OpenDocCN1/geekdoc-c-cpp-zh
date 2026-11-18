

## 程序 88：把文件归档！

由于某些脑残的程序要求，以下函数必须从 FILE 复制到 ostream。为什么它无法工作？

```
1 /********************************************************************
2 * copy -- Copy the input file to the output *
3 * file. *
4 ********************************************************************/
5 #include <cstdio>
6 #include <iostream>
7 #include <fstream>
8
9 /********************************************************************
10 * copy_it -- Copy the data *
11 * *
12 void copy_it(
13 FILE *in_file, // Input file
14 std::ostream &out_file // Output file
15 )
16 {
17 int ch; // Current char
18
19 while (1) {
20 ch = std::fgetc(in_file);
21 if (ch == EOF)
22 break;
23 out_file << ch;
24 }
25 }
26
27 int main()
28 {
29 // The input file
30 FILE *in_file = std::fopen("in.txt", "r");
31
32 // The output file
33 std::ofstream out_file("out.txt");
34
35 // Check for errors
36 if (in_file == NULL) {
37 std::cerr <<
38 "Error: Could not open input\n";
39 exit (8);
40 if (out_file.bad()) {
41     std::cerr <<
42     "Error: Could not open output\n";
43     exit (8);
44     }
45     // Copy data
46     copy_it(in_file, out_file);
47      
48     // Finish output file
49     std::fclose(in_file);
50     return (0);
51     }
```

(下一提示 10。答案 99。)

- "符号表已满 - 致命堆错误；请去当地 Apple 经销商处购买 RAM 升级"
- "字符串字面量过长（我允许你有 512 个字符，这比 ANSI 说的我应该允许的多 3 个）"
- "强制类型转换（cast）必须是标量；ANSI 3.3.4；第 39 页，第 10-11 行（我知道你不在乎，我只是想惹你）"
- "一行中错误太多（减少一些）"
- "不能将 void 类型强制转换为 void 类型（因为 ANSI 规范就是这么说的，就是这样）"
- "... 并且主说，‘看啊，switch 语句内部只能有 case 或 default 标签’""
- "在你程序的这个位置，typedef 名称完全让我感到惊讶"
- "‘Volatile’ 和 ‘Register’ 不可混合"
- "你不能修改常量、逆流而上、与美国国税局争论获胜，或让这个编译器满意"
- "这个联合体已经有一个完美的定义了"
- "嗯？"
- "不能随便摆弄 'void *'"
- "这个结构体已经有一个完美的定义了"
- "我们已经做过这个函数了"
- "这个标签是来自包含该标签的块之外的 goto 的目标，且该块带有初始化器的自动变量，而且你的窗口不够宽，无法读完这条完整的错误消息"
- "管我多疑吧，但在注释中发现 '/*' 让我感到可疑"

## 程序 89：就算我多疑，也不代表程序不是在针对我

为了说明 setjmp 库函数的一个问题，我创建了一个 v_string 类。此函数的测试代码（不包括 setjmp 问题）如下所示。

我现在总是尽量小心编码，以避免错误和内存泄漏。然而，这个程序却因为我太小心而失败。这是怎么回事？

```
1 /**********************************************************************
2 * Combine strings with a variable length
3 * string class.
4 ************************************************************************/
5 #include <iostream>
6 #include <cstring>
7
8 /**********************************************************************
9 * v_string -- variable length C style string
10 *
11 * Member functions:
12 * set -- set the value of the string.
13 * get -- get the data from the string.
14 *
15 ************************************************************************/
16 class v_string
17 {
18 public:
19 const char *data; // The data
20 // Default constructor
21 v_string(): data (NULL) {}
22 v_string(const char *const i_data) :
23 data (strdup(i_data))
24 {}
25 // Destructor
26 ~v_string(void)
27 {
28 // Note: delete works
29 // even if data is NULL
30 delete [] data;
31 data = NULL;
32 }
33 // Copy constructor
34 v_string(const v_string &old)
35 {
36 if (data != NULL)
37 {
38 delete[] data;
39 data = NULL;
40 }
41 data = strdup(old.data);
42 }
43 // operator =
44 v_string & operator = (
45 const v_string &old)
46 {
47 if (this == &old)
48 return (*this);
49
50 if (data != NULL)
51 {
52 delete[] data;
53 data = NULL;
54 }
55 if (old.data == NULL)
56 {
57 data = NULL;
58 return (*this);
59 }
60
61 data = strdup(old.data);
62 return (*this);
63 }
64 public:
65 // Set a value
66 void set(
67 // New string value
68 const char *const new_data
69 )
70 {
71 if (data != NULL)
72 {
73 delete [] data;
74 data = NULL;
75 }
76 data = strdup(new_data);
77 }
78
79     // Returns the value of the string
80     const char * const get(void) const
81     {
82         return (data);
83     }
84 };
85 /**********************************************************************
86  * operator + -- Combine two  v_strings                                *
87  ************************************************************************/
88 v_string operator + (
89     const v_string &first,    // First string
90     const v_string &second    // Second string
91 )
92 {
93     char tmp[100];        // Combined string
94
95     strcpy(tmp, first.get());
96     strcat(tmp, second.get());
97
98     // Strings put together
99     v_string together(tmp);
100    return (together);
101 }
102
103 /**********************************************************************
104  * combine -- Combine two strings and                                  *
105  *     print the result.                                               *
106  ************************************************************************/
107 static void combine(
108     const v_string &first,  // First string
109     const v_string &second  // Second string
110 )
111 {
112     v_string together; // Strings put together
113     together = first + second;
114
115     std::cout << "Combination " <<
116         together.get() << '\n';
117 }
118
119 int main()
120 {
121     // Strings to combine
122     v_string first("First:");
123     v_string second("Second:");
124     combine(first, second);
125     return (0);
126 }
```

(下一提示 65。答案 115。)

## 程序 90：像从圆木上滚下来一样容易

为了追踪内存泄漏，我们聪明的程序员决定通过重新定义全局函数，在 new 和 delete 中加入日志信息。虽然 C++ 允许这样做，但他的程序仍然会崩溃。为什么？

```
1 /******************************************************************
2 * simple debugging library that overrides the *
3 * standard new and delete operators so that we *
4 * log all results. *
5 ********************************************************************/
6 #include <iostream>
7 #include <fstream>
8 #include <cstdlib>
9
10 // Define the file to write the log data to
11 std::ofstream log_file("mem.log");
12
13 /******************************************************************
14 * operator new -- Override the system new so
15 * that it logs the operation. This is
16 * useful for debugging. *
17 *
18 * Note: We have verified that the real new
19 * calls malloc on this system. *
20 *
21 * Returns a pointer to the newly created area. *
22 ********************************************************************/
23 void *operator new(
24     // Size of the memory to allocate
25     const size_t size
26 )
27 {
28     // Result of the malloc
29     void *result = (void *)malloc(size);
30
31     log_file <<
32         result << " =new(" <<
33         size << ")" << std::endl;
34
35     return (result);
36 }
37 /********************************************************************
38 * operator delete -- Override the system
39 * delete to log the operation. This is
40 * useful for debugging.
41 *
42 * Note: We have verified that the real delete
43 * calls free on this system.
44 ********************************************************************/
45 void operator delete(
46 void *data // Data to delete
47 )
48 {
49 log_file << data << " Delete" << std::endl;
50 free (data);
51 }
52
53 // Dummy main
54 int main()
55 {
56 return (0);
57 }
```

(下一提示 212。答案 110。)

> 高级编程语言定律：让程序员能够用英语编写代码，你会发现程序员无法用英语写作。

