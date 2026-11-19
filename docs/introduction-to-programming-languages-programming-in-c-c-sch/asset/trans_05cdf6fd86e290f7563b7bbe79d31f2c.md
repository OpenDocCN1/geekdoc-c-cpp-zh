
```c
free(*ptrToHead);
*ptrToHead = NULL;
}
else {
    toDelete = *ptrToHead;
    *ptrToHead = (*ptrToHead)->next;
    free(toDelete->plink);
    free(toDelete);
    toDelete = NULL;
}
printf("\nA container node was deleted.\n");
}

/***********************************************************************/
// Recursively delete the entire list given the head of a linked list.
void deleteAll(struct container** ptrToHead) {
    struct container* pnext;
    if (*ptrToHead == NULL) {
        return;
    }
    else {
        deleteOne(ptrToHead);
        deleteAll(ptrToHead);
    }
};

// Read the input from the user.
char * get_name() {
    char * p = (char *) malloc(32); // Use dynamic memory which does not go out of scope
    printf("Please enter a name for the search: ");
    scanf("%s", p);
    return p;
};

/***********************************************************************/
// Inserts the person to the sorted place. Note: A < a, and A will be ordered first.
int insertion(struct container** ptrToHead) {
    int i = 0;
    struct container* newNode = NULL, *iterator = NULL, *follower = NULL;
    struct person* newPerson = NULL;
    newNode = (struct container*) malloc(sizeof(struct container));
    // Case 1: The program is out of memory.
    if (newNode == NULL) {
        printf("Fatal Error: Out of Memory. Exiting now.");
        return 0;
    }
    // Case 2: The structure still has unfilled slots.
    else {
        newPerson = (struct person*) malloc(sizeof(struct person));
        if (newPerson == NULL) {
            printf("Fatal Error: Out of Memory. Exiting now.");
            return 0;
        }
        else {
            printf("Enter the name:\n");
            scanf("%s", newPerson->name);
            printf("Enter the phone number:\n");
            scanf("%d", &newPerson->phone);
            printf("Enter the e-mail:\n");
            scanf("%s", newPerson->email);
            do {
                printf("Enter the degree: select 0 for diploma, select 1 for bachelor, select 2 for master, or select 3 for doctor:\n");
                scanf("%d", &newPerson->degree);
            } while (newPerson->degree < diploma || newPerson->degree > doctor);
        }
        newNode->plink = newPerson;
        if (*ptrToHead == NULL) {
            *ptrToHead = newNode;
            (*ptrToHead)->next = NULL;
            return 0;
        }
        else if {
            if (strcmp(newPerson->name, (*ptrToHead)->plink->name) < 0) {
                newNode->next = *ptrToHead;
                *ptrToHead = newNode;
                return 0;
            }
            iterator = *ptrToHead;
            follower = iterator;
            while (iterator != NULL) {
                if (strcmp(newPerson->name, iterator->plink->name) < 0) {
                    newNode->next = iterator;
                    follower->next = newNode;
                    return 0;
                }
                follower = iterator;
                iterator = iterator->next;
            }
        }
        follower->next = newNode;
        newNode->next = NULL;
        return 0;
    }
}

/**********************************************************************************/
// Print the name, e-mail, phone, and education level of each person.
// It calls the helper printFirst to recursively print the list
void print_all(struct container* root) {
    struct container* iterator = root;
    //Case 1: The structure is empty
    if (iterator == NULL) {
        printf("\nNo entries found.\n");
        return;
    }
    // Case 2: The structure has at least one item in it
    else{
        printFirst(root);
        return;
    }
};

void printFirst(struct container* root) {
    if (root != NULL){
        printf("\nname = %s\n", root->plink->name);
        printf("email = %s\n", root->plink->email);
        printf("phone = %d\n", root->plink->phone);
        switch (root->plink->degree) {
        case diploma:
            printf("degree = diploma\n");
            break;
        case bachelor:
            printf("degree = bachelor\n");
            break;
        case master:
            printf("degree = master\n");
            break;
        case doctor:
            printf("degree = doctor\n");
            break;
        default:
            printf("System Error: degree information corruption.\n");
            break;
        }
        printFirst(root->next);
    }
}
/**********************************************************************/
//Find a person by comparing names given the head of the linked list.
struct container* search(struct container* root, char* sname) {
    struct container* iterator = root;
    while (iterator != NULL) {
        if (strcmp(sname, iterator->plink->name) == 0) {
            printf("\n\nname = %s\n", iterator->plink->name);
            printf("email = %s\n", iterator->plink->email);
            printf("phone = %d\n", iterator->plink->phone);
            switch (iterator->plink->degree) {
            case diploma:
                printf("degree = diploma\n");
                break;
            case bachelor:
                printf("degree = bachelor\n");
                break;
            case master:
                printf("degree = master\n");
                break;
            case doctor:
                printf("degree = doctor\n");
                break;
            default:
                printf("System Error: degree information corruption.\n");
                break;
            }
            free(sname); // garbage collection
            return iterator;
        }
        iterator = iterator->next;
    }
    printf("The name does not exist.\n");
    free(sname); // garbage collection
    return iterator;
};
```

## 2.11 总结

在本章中，我们从编写命令式 C/C++ 程序的基本问题入手，涵盖了语言中的重要和高级主题。重点是与 Java 有显著不同的主题。我们讨论的主要主题包括：

- 编写简单 C/C++ 程序的入门；
- 使用语法图的 C/C++ 控制结构；
- 内存位置、内存地址、变量名、变量地址以及变量中存储的值之间的关系；
- 指针和指针变量、引用和解引用；
- 基于数组和基于指针的字符串操作；
- 引入常量的三种不同方式：宏、const 和枚举类型；
- 结构类型和复合数据类型；
- 文件类型和文件操作；
- 三种主要参数传递机制：按值调用、按地址调用和按别名调用；
- 递归结构；以及
- 模块化设计的简要介绍。更多模块化设计将在 C++ 章节中讨论。

表 2.5 总结了 C 和 C++ 以及 Java 支持的功能。如表所示，C 和 C++ 允许更大的灵活性，而 Java 则更受限制。

| 特性 | C 和 C++ | Java |
|---|---|---|
| 宏 | 是 | 否 |
| 内联 | 是 | 是 |
| 全局变量 | 是 | 否 |
| 静态变量 | 是 | 是 |
| 指针 | 是 | 否 |
| 所有类型的值语义 | 是 | 基本类型 |
| 所有类型的引用语义 | 是 | 引用类型 |
| 字符串类型 | char 数组 | 是 |
| 联合类型 | 是 | 否 |
| 参数传递：按值调用 | 是 | 基本类型 |
| 参数传递：按别名调用 | 仅限 C++ | 否 |
| 参数传递：按地址调用 | 是 | 引用类型 |
| 递归调用和精妙四步抽象方法的应用 | 是 | 是 |

表 2.5. C/C++ 与 Java 的功能比较。

## 2.12 作业、编程练习和项目

1. 选择题。每题只能选一个答案。如果多个答案均可接受，请选择最佳答案。

- **1.1** 现代编程实践中的前向声明
  - [ ] 提供抽象层。
  - [ ] 从不必要。
  - [ ] 如果包含 <iostream> 则不需要。
  - [ ] 没有用。

- **1.2** C 语言没有布尔类型是因为
  - [ ] C 不是为处理逻辑操作而设计的。
  - [ ] C 使用强类型检查。
  - [ ] 布尔值可以表示为整数。
  - [ ] C++ 已经定义了布尔类型。

- **1.3** 如果两个函数互相递归，则意味着
  - [ ] 一个函数定义在另一个函数内部。
  - [ ] 它们互相调用。
  - [ ] 每个函数调用自身。
  - [ ] 它们互相独立。

- **1.4** 假设字符串声明为 `char str[] = "alpha"`，`sizeof (str)` 的返回值是多少？
  - [ ] 1
  - [ ] 5
  - [ ] 6
  - [ ] 7
  - [ ] 40

- **1.5** 假设两个指针声明为：`char *str1 = "alpha", *str2;`
  下面哪个赋值语句会导致语义错误？
  - [ ] `str1 = str1;`
  - [ ] `str2 = 0;`
  - [ ] `str1 = str1+1;`
  - [ ] `*str2 = "Hi";`

- **1.6** 下面哪个声明会导致编译错误？
  - [ ] `char s[5];`
  - [ ] `char s[3] = "hello";`
  - [ ] `char s[];`
  - [ ] `char s[] = {'s', 't', 'r'};`

- **1.7** 给定声明：`int i = 25, *j = &i, **k = &j;`
  下面哪个操作会改变变量 `i` 的值？
  - [ ] `j++;`
  - [ ] `k++;`
  - [ ] `(*k)++;`
  - [ ] `(**k)++;`

- **1.8** 给定声明：`int i = 25, *j = &i, **k = &j;`
  下面哪个操作会导致编译错误？
  - [ ] `i++;`
  - [ ] `(&i)++;`
  - [ ] `(*j)++;`
  - [ ] `(**k)++;`

- **1.9** 编译器可以添加到结构体中的填充字节的最大数量是多少？
  - [ ] 1
  - [ ] 2
  - [ ] 3
  - [ ] 超过 3

- **1.10** 枚举类型的值在内存中存储为
  - [ ] 布尔型
  - [ ] 双精度浮点型
  - [ ] 整型
  - [ ] 字符串型
