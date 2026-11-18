

(下一提示 328。答案 40。)

## 程序 96：纯粹的乐趣

这个程序基于一个简单的想法。让 list 类处理链表，派生类处理数据。

但运行时它会崩溃。为什么？

```
1 /********************************************************************
2  * simple linked list test.
3  ********************************************************************/
4 #include <iostream>
5 #include <malloc.h>
6 #include <string>
//********************************************************************
8  * list -- Linked list class.
9  *     Stores a pointer to void so you can
10  *     stick any data you want to in it.
11  *
12  * Member functions:
13  *     clear -- clear the list
14  *     add_node -- Add an item to the list
15 ********************************************************************/
16 class list {
17 private:
18 /*
19  * Node -- A node in the linked list
20  */
21 class node {
22 private:
23 // Data for this node
24 void *data;
25
26 // Pointer to next node
27 class node *next;
28
29 // List class does the work
30 friend class list;
31
32 // Constructor defaults
33 // Destructor defaults
34
35 // No copy constructor
36 node(const node &);
37
38 // No assignment operator
39 node &operator = (const node &);
public:
    node(void) :
        data(NULL), next(NULL) {}
};
//--------------------------------
node *first;   // First node in the list

/*
 * Delete the data for the node.
 * Because we don't know what type of
 * data we have, the derived class does
 * the work of deleting the data
 * through the delete_data function.
 */
virtual void delete_data(void *data) = 0;
public:
// Delete all the data in the list
void clear(void) {
    while (first != NULL)
    {
        // Pointer to the next node
        class node *next;

        next = first->next;
        delete_data(first->data);
        delete first;
        first = next;
    }
}

// Constructor
list(void): first(NULL) {};

// Destructor. Delete all data
virtual ~list(void) {
    clear();
}

// Add a node to the list
void add_node(
    void *data   // Data to be added
) {
    class node *new_node;

    new_node = new node;
    new_node->data = data;
    new_node->next = first;
87             first = new_node;
88             }
89         };
90 /**********************************************************************
91  * string_list -- A linked list containing
92  *              strings.
93  *
94  * Uses the list class to provide a linked list
95  * of strings.
96  *
97  * Member functions:
98  *     add_node -- Adds a node to the list.
99  ************************************************************************/ 
100 class string_list : private list
101 {
102     private:
103         // Delete a node
104         void delete_data(
105             void *data        // Data to delete
106         ) {
107             free(data);
108             data = NULL;
109         }
110     public:
111         // Add a new node to the list
112         void add_node(
113             // String to add
114             const char *const data
115         ) {
116             list::add_node((void *)strdup(data));
117         }
118 };
119
120 int main()
121 {
122     // List to test things with
123     string_list *the_list = new string_list;
124
125     the_list->add_node("Hello");
126     the_list->add_node("World");
127
128     delete the_list;
129     the_list = NULL;
130
131     return (0);
132 }
```

## 第 8 章：专家困惑

欢迎来到本书最艰难的部分之一。本节中的几个程序旨在难倒即使是最资深的 C 或 C++ 程序员。你可能以为自己了解编程的一切，但接下来提出的问题都是最艰难、最困难的问题。

本章只有三个问题。如果你解出一个，可以自称专家。解出两个，我会感到惊讶。解出全部三个，你可以自称冠军。

## 程序 97：再次问候

下面的程序打印什么？

```
1 /********************************************************************
2 * Normally I would put in a comment explaining *
3 * what this program is nominally used for. *
4 * But in this case I can figure out no *
5 * practical use for this program. *
6 *********************************************************************/
7 #include <stdio.h>
8 #include <unistd.h>
9 #include <stdlib.h>
10
11 int main()
12 {
13 printf("Hello ");
14 fork();
15 printf("\n");
16 exit(0);
17 }
```

(下一提示 214。答案 50。)

莎士比亚给我们留下了古老的问题：“生存还是毁灭？”计算机科学给出了答案：“FF”。

```
0x2B | ~0x2B == 0xFF
```

### 注意

大多数时候，当我向非技术人员讲这个笑话时，他们只是奇怪地看着我。技术人员倾向于思考一分钟，然后说：“你说得对。”大约一百人中只有一个人会真的笑。

## 程序 98：抗调试

程序员有一个巧妙的想法。他会把一堆代码放在一个：

```
if (debugging)
```

语句中。然后他会运行程序，当他想要调试输出时，他会使用交互式调试器将 debugging 从 0 改为 1。但他的代码即将让他大吃一惊。

```
1 /********************************************************************
2 * Code fragment to demonstrate how to use the *
3 * debugger to turn on debugging. All you *
4 * have to do is put a breakpoint on the "if" *
5 * line and change the debugging variable. *
6 ********************************************************************/
7 extern void dump_variables(void);
8
9 void do_work()
10 {
11 static int debugging = 0;
12
13 if (debugging)
14 {
15 dump_variables();
16 }
17 // Do real work
18 }
```

(下一提示 147。答案 84。)

在 UNIX 操作系统下，创建文件很容易。
因此，用户倾向于创建大量文件，占用大量
文件空间。据说，所有 UNIX 系统中唯一标准的
东西就是每日消息，告诉用户清理他们的文件。

> — Early UNIX administrator's guide
> ——早期 UNIX 管理员指南

## 程序 99：幽灵文件

我们的目录中没有名为 `delete.me` 的文件。那么为什么这个程序一直告诉我们要删除它？

```
/********************************************************************
 * delete_check -- Check to see if the file                           *
 * delete.me exists and tell the user                                 *
 * to delete it if it does.                                           *
 ********************************************************************/

#include <iostream>
#include <unistd.h>
#include <cstdio>

int main()
{
    // Test for the existence of the file
    if (access("delete.me", F_OK)) {
        bool remove = true;
    }
    if (remove) {
        std::cout <<
            "Please remove 'delete.me'\n";
    }
    return (0);
}
```

(下一 [提示 98.](https://example.com/hint98). [答案 35.](https://example.com/answer35).)

> Wherein I spake of most disastrous changes,
> Of moving accidents by flood and field,
> Of hair-breath 'scapes i' the imminent deadly breath.
> 
> - Shakespeare, on porting programming
>
> Bloody instruction which, being learned, return to plague the inventor.
> 
> - Shakespeare, on maintenance programming
> 
> 我谈及最灾难性的变化，
> 水陆之上的惊险意外，
> 惊险逃亡于致命气息之中。
> 
> ——莎士比亚，论移植编程
>
> 血腥的教导，一旦学会，便会回头困扰发明者。
> 
> ——莎士比亚，论维护编程

## 第 9 章：移植之路通向地狱

C++ 应该是一种可移植语言。“应该是”这个词很美妙：它解释了我们如何能够找到本章的所有程序。

## 程序 100：前往里约

Rio 是一款 MP3 音乐播放器。我为这个设备编写了一些 Linux 软件。
每个数据块以一个 16 字节的控制结构结束。
我仔细布局了 struct 语句，以确保块结构正确，但当我测试程序时，我的 Rio 却不断
丢失块。

到底发生了什么？

```
/********************************************************************
* A small part of a set of routines to
* download music to a RIO mp3 player.
*
* Full sources for the original can be found
* at http://www.oualline.com.
*
* This just tests the writing of the end of
* block structure to the device.
********************************************************************/
#include <stdio.h>
/*
* The 16 byte end of block structure for a Rio.
* (We'd label the fields if we knew what they
* were.)
*/
struct end_block_struct
{
    unsigned long int next_512_pos;    // [0123]
    unsigned char next_8k_pos1;        // [4]
    unsigned char next_8k_pos2;        // [5]
    unsigned long int prev_251_pos;    // [6789]
    unsigned char prev_8k_pos1;        // [10]
    unsigned char prev_8k_pos2;        // [11]
    unsigned short check_sum;          // [12,13]
    unsigned short prev_32K_pos;       // [14,15]
};
*/
```

