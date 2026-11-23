

## 字符串匹配

每个文字处理程序都有一个搜索功能，你可以在其中搜索长文本文件中任何特定单词的所有出现。为此，我们需要字符串匹配算法。

## 暴力搜索

我们有一个想要在文本中搜索的模式。模式的长度为 m，文本的长度为 n。其中 m < n。

暴力搜索算法将检查文本中所有可能的 “i” 值的模式，其中 “i” 的值范围从 0 到 n-m。模式与文本从左到右逐字符比较。当检测到不匹配时，则通过将比较窗口移动一个字符来比较模式。

### 示例 14.1:

```
int BruteForceSearch(char *text, char *pattern)
{
    int i=0, j=0, count = 0;
    const int n = strlen(text);
    const int m = strlen(pattern);

    while (i<=n-m)
    {
        j=0;
        while (j<m && pattern[j]== text[i+j])
        j++;
        if (j==m)
        return(i);
        i++;
    }
    return -1;
}
```

该算法最坏情况下的时间复杂度为 O(m*n)，我们在文本末尾找到了模式，或者根本没有找到模式。
该算法的最好情况时间复杂度为 O(m)，该算法的平均时间复杂度为 O(n)

## Robin-Karp 算法

Robin-Karp 算法与暴力算法有些相似。因为模式与每个文本框进行比较。不是在每个位置比较模式，而是比较哈希代码，只执行一次比较。模式的哈希代码与文本窗口的哈希代码进行比较。我们尽量保持哈希代码尽可能唯一。

良好哈希代码的两个特点是：

- 碰撞应尽可能排除。
- 文本的哈希代码必须在常数时间内计算。

当哈希代码匹配但模式不匹配时，发生碰撞。
常数时间计算，一个成员离开窗口，一个新数字进入窗口。

乘以 2 等同于左移操作。乘以 2^(m-1) 等同于左移 m-1 次。我们希望多次进行此操作，因此只需将其存储在变量 pow(m) = 2^(m-1) 中。

我们不想进行大乘法运算，因此使用与素数的模运算。

### 示例 14.2:

```
int RobinKarp(char *text, char *pattern)
{
    int n=strlen(text);
    int m=strlen(pattern);
    int i, j;
    int prime = 101;
    int powm=1;
    int TextHash=0, PatternHash=0;

    if(m==0 || m>n)
        return -1;

    for (i = 0; i < m-1; i++)
        powm = (powm << 1) % prime;

    for (i = 0; i < m; i++)
    {
        PatternHash = ((PatternHash << 1) + pattern[i]) % prime;
        TextHash = ((TextHash << 1) + text[i]) % prime;
    }

    for(i=0;i<=(n-m);i++)
    {
        if(TextHash == PatternHash)
        {
            for (j = 0; j < m; j++)
            {
                if(text[i+j] != pattern[j])
                    break;
            }

            if (j == m)
                return i;
        }
        TextHash = (((TextHash - text[i]*powm) << 1) + text[i+m]) % prime;

        if(TextHash < 0)
            TextHash = (TextHash + prime);
    }
    return -1;
}
```

## Knuth-Morris-Pratt 算法

模式移位后，暴力算法会忘记之前匹配符号的所有信息。这就是为什么其最坏情况时间复杂度为 O(mn)。

Knuth-Morris-Pratt 算法利用了之前比较中计算的这些信息。它从不重新比较整个文本。

它使用模式的预处理。预处理需要 O(m) 时间，整个算法为 O(n)。

预处理步骤：我们尝试在模式的不同前缀中找到模式的边界。

前缀是出现在字符串开头的字符串。
真前缀是不是完整字符串的前缀。其长度小于字符串的长度。
后缀是出现在字符串结尾的字符串。
真后缀是不是完整字符串的后缀。其长度小于字符串的长度。
边界是既是真前缀又是真后缀的字符串。

![](img/d30fe075b79bcfb1f5ef7440f98517d8_497_0.png)

### 示例 14.3:

```
void KMPPreprocess(char* pattern, int* ShiftArr)
{
    const int m = strlen(pattern);
    int i = 0, j = -1;
    ShiftArr[i] = -1;

    while(i < m)
    {
        while(j >= 0 && pattern[i] != pattern[j])
            j = ShiftArr[j];
        i++;
        j++;
        ShiftArr[i] = j;
    }
}
```

我们必须对文本循环外层循环，对模式循环内层循环，当我们匹配了文本和模式不匹配时，我们移动文本使得考虑最宽的边界，然后在此移位后继续其余的模式匹配。如果再次发生不匹配，则采取下一个不匹配。

![](img/d30fe075b79bcfb1f5ef7440f98517d8_498_0.png)

### 示例 14.4:

```
int KMP(char *text, char *pattern)
{
    int i=0, j=0, count = 0;
    const int n = strlen(text);
    const int m = strlen(pattern);

    int* ShiftArr = (int *)calloc(m+1, sizeof(int));

    KMPPreprocess(pattern,ShiftArr);

    while (i<n)
    {
        while (j>=0 && text[i]!=pattern[j])
            j=ShiftArr[j];
        i++;
        j++;
        if (j==m)
        {
            return (i - m);
        }
    }
    return -1;
}
```

### 示例 14.5: 使用相同的 KMP 算法查找模式在文本中出现的次数。

```
int KMPFindCount(char *text, char *pattern)
{
    int i=0, j=0, count = 0;
    const int n = strlen(text);
    const int m = strlen(pattern);
    int* ShiftArr = (int *)calloc(m+1, sizeof(int));
    KMPPreprocess(pattern,ShiftArr);
    while (i<n)
    {
        while (j>=0 && text[i]!=pattern[j])
            j=ShiftArr[j];
        i++;
        j++;
        if (j==m)
        {
            count++;
            j=ShiftArr[j];
        }
    }
    return count;
}
```

## 字典 / 符号表

符号表是字符串（键）与可以是任何类型的值之间的映射。值可以是整数，如出现次数、单词的字典含义等等。

## 字符串的二叉搜索树 (BST)

二叉搜索树 (BST) 是实现符号表的最简单方法。可以使用简单的 strcmp() 函数来比较两个字符串。如果所有键都是随机的，且树是平衡的。那么平均键查找可以在 O(logn) 时间内完成。

![](img/d30fe075b79bcfb1f5ef7440f98517d8_501_0.png)

### 作为字典的二叉搜索树

以下是用于将字符串作为键存储的二叉搜索树的实现。这将跟踪文本中单词的出现次数。

### 示例 14.6:

```
#include<stdio.h>
#include<stdlib.h>
#include<string.h>
#include<iostream>
using namespace std;

struct treeNode_t{
    char* value;
    int count;
    treeNode_t* lChild;
    treeNode_t* rChild;
};

typedef treeNode_t* treePtr;

void printTree(treePtr root)/* pre order */
{
    if(root)
    {
        cout << " value is :" << root->value;
        cout << " count is :" << root->count << endl;
        printTree(root->lChild);
        printTree(root->rChild);
    }
}

treePtr insertNode(char *value, treePtr root)
{
    int compare;
    if(root==NULL)
    {
        root=(treePtr)malloc(sizeof(treeNode_t));
        if(root==NULL)
        {
            printf("failed memory shortage ...");
            return root;
        }
        root->value = (char*)malloc((1+strlen(value))*sizeof(char));
        strcpy(root->value,value);
        root->lChild=root->rChild=NULL;
        root->count=1;
    }
    else
    {
        compare=strcmp(root->value,value);
        if(compare==0)
        {
            root->count++;
        }
        else if(compare==1)
        {
            root->lChild=insertNode(value,root->lChild);
        }
        else
        {
            root->rChild=insertNode(value,root->rChild);
        }
    }
    return root;
}

void insertNode(char* value, treePtr *ptrRoot)
{
    *ptrRoot = insertNode(value,*ptrRoot);
}

void freeTree(treePtr* rootPtr)
{
    *rootPtr=freeTree(*rootPtr);
}

treePtr freeTree(treePtr root)
{
    if(root)
    {
        freeTree(root->lChild);
        freeTree(root->rChild);
        free(root->value);
        free(root);
}

