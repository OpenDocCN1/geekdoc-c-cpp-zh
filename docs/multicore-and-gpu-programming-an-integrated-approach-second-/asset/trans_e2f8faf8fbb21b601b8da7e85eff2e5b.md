

变体不可用和/或需要线程安全，尽管这可能会带来显著的性能惩罚。

例如，清单 8.41 使用非可重入的 strtok 解析函数，通过在使用 strtok 时阻止对其的访问来实现线程安全，从而使程序实际上变为串行。

清单 8.41：一个多线程程序，使用任务并发解析两个字符串。锁确保每次只有一个线程可以使用 strtok 函数。

```cpp
// File : thrsafe_strtok.cpp
// ...
omp_lock_t l;
//
void threadSafeParse (char *s, const char *delim)
{
  omp_set_lock (&l); // acquire the lock
  char *tok;
  tok = strtok (s, delim);
  while (tok)
  {
    printf ("Thread %i : %s\n", omp_get_thread_num (), tok);
    tok = strtok (NULL, delim);
  }
  omp_unset_lock (&l); // release the lock
}
//
int main (int argc, char *argv[])
{
  if (argc != 4)
  {
    fprintf (stderr, "Usage: %s string1 string2 delim\n", argv[0]);
    exit (EXIT_FAILURE);
  }
  char *str1 = argv[1], *str2 = argv[2], *delim = argv[3];
  #pragma omp parallel
  {
  #pragma omp single
  {
  // one task per input string
  #pragma omp task
  threadSafeParse (str1, delim);
  #pragma omp task
  threadSafeParse (str2, delim);
  }
  }
  }
  exit (EXIT_SUCCESS);
}
```

17 strtok 不是可重入的，因为它在连续调用之间存储对正在被标记化的字符串的引用。

我们的示例有点平淡，因为我们确实有一个可重入的变体，即 `strtok_r` 函数。但我们将继续使用它，以回答一个有趣的问题：我们是否 _需要_ 锁才能拥有一个线程安全的函数？

如果你已经阅读过第 4 章，你可能知道答案：不，但如果我们确实使用锁，当然会更方便。

一个可重入的字符串标记化函数，类似于 `strtok_r`，可以如下构建：

### 清单 8.42：一个可重入的字符串标记化函数（`strtokV2`）和一个使用它来解析字符串的函数 `strParse`。

```cpp
// File : thrsafe_strtokV2.cpp
char *strtokV2 (char *s, const char *delim, char **aux)
{
    int idx1 = 0, idx2 = -1;
    char needle[2] = { 0 };
    char *token = NULL;
    int i;
    char *temp = s;
    if (s == NULL) {
        temp = aux;
    }
    // iterate over all characters of the input string
    for (i = 0; temp[i]; i++)
    {
        needle[0] = temp[i];
        // check if a character matches a delimiter
        if (strstr (delim, needle) == NULL) // strstr is reentrant
        {
            idx1 = idx2 + 1; // get the index boundaries of the token
            idx2 = i;
            if (idx1 == idx2) // is it a token or a delimiter following another?
            {
                temp[i] = 0;
                *aux = temp + i + 1;
                token = temp + idx1;
                break;
            }
        }
    }
    // repeat checks for the token preceding the end of the string
    if (!token)
    {
        idx1 = idx2 + 1;
        idx2 = i;

        if (idx1 == idx2)
        {
            *aux = temp + 1;
            token = temp + idx1;
        }
    }

    return token;
}
//--------------------------------------------------------------
void strParse (char *s, const char *delim)
{
    char *state;

    char *tok;

    tok = strtokV2 (s, delim, &state);

    while (tok)
    {
        printf ("Thread %i : %s\n", omp_get_thread_num (), tok);
        tok = strtokV2 (NULL, delim, &state);
    }
}
```

上面的 strtokV2 函数是 strtok 或 strtok_r 的直接替代品。strParse 函数（第 91-102 行）中的代码与使用 C 库的 strtok_r 函数的串行版本相同。strtokV2 完全依赖于自动变量和调用者提供的变量，这意味着它是可重入的。其操作可以归纳为以下几点：

- s（如果 s 为 NULL 则为 aux）指针用于初始化一个临时指针（temp），并遍历输入的字符，直到遇到零值（第 57 行的 for 循环）
- strstr 函数用于检查被检查的字符（temp[i]）是否匹配指定的分隔符集合中的任何一个（第 61 行）。idx1 和 idx2 索引指向检测到的标记的开头和结束。显然，如果它们重合，则我们有一个空字符串，将被跳过（第 65 行的检查）。
- 如果我们有一个非零长度的标记，我们通过在分隔符的位置插入字符串结束符来标记其结束（第 67 行），并为下一次调用返回搜索字符串的开头给调用者（第 68 行）。函数通过返回标记的地址来结束。
- 第 78-84 行与第 63-71 行共享大部分逻辑，用于处理输入字符串中最后一个标记的情况。

然而，它不是线程安全的！如果两个线程尝试使用相同的字符串作为参数调用 strtokV2，结果将是不可预测的。如果我们试图由多个线程解析同一字符串，我们可能会追求两种结果之一：(a) 所有线程都获得相同的标记，或 (b) 每个标记只产生一次，因为线程“遍历”字符串。这两种结果在可重入的 strtokV2 中都不可行。

获得一个线程安全且可重入的 strtok 变体具有挑战性，因为字符数组从未考虑过并发设计。以下函数通过更改函数行为（前置条件和后置条件）来做出妥协，以提供这些功能：第一次调用函数时需要将第三个参数设置为 NULL（而不是被忽略），而所有后续调用以获取剩余标记时需要提供原始字符串的地址（而不是 NULL）。

这样做的原因是允许函数维护一个当前由线程处理的字符串列表。不允许两个或多个线程同时处理同一字符串。当从字符串中提取最后一个标记时，原始字符串的地址将从列表中移除，从而允许其未来重用。

### 清单 8.43：一个可重入且线程安全的字符串标记化函数（strtokV3）。仅显示对清单 8.42 的更改。

```cpp
// File : thrsafe_strtokV3.cpp
//
#include <set>
#include <mutex>

char *strtokV3 (char *s, const char *delim, char **aux)
{
    static set < char * > inProc;
    static mutex l;

    // add s to the set of strings being processed or return NULL on unique_lock < mutex > ul (l);
    if (*s == NULL && !inProc.insert (s).second == false)
        return NULL;
    ul.unlock ();

    int idx1 = 0, idx2 = -1;
    char needle[2] = { 0 };
    char *token = NULL;
    int i;

    if (*s == NULL)
    {
        temp = *aux;
        if (temp == *aux)
        {
            s[0] = 0;
        }
    }

    // iterate over all characters of the input string
    for (i = 0; temp[i]; i++)
    {
        ...
    }
    // repeat checks for the token preceding the end of the string
    if (*token)
    {
        ...
    }
    // remove s from inProc if done
    ul.lock ();
    if (*token == NULL)
        inProc.erase (s);
    }
    return token;
}
//
void threadSafeParse (char *s, const char *delim)
{
    char *state = NULL;
    char *tok;
    tok = strtokV3 (s, delim, &state);
    while (tok)
    {
        printf ("Thread %i : %s\n", omp_get_thread_num (), tok);
        usleep (1);
        tok = strtokV3 (s, delim, &state);
    }
}
```

第 133 行和第 139 行的省略号分别表示使用了与清单 8.42 中第 59–72 行和第 78–84 行相同的代码。threadSafeParse 函数遵循上述指南。

strtokV3 函数的核心更改是入口块（第 114–117 行）和退出块（第 143–145 行）。在第 110 行定义的指针的静态集合 inProc 用于维护正在处理的字符串记录。进入函数时，使用互斥量 l 建立临界区，在其中我们尝试将原始字符串 s 的指针插入集合，条件是第三个参数 *aux 为 NULL。*aux 为 NULL 表示某个线程针对特定 s 对函数的第一次调用。如果插入失败，这意味着另一个线程正在处理这个确切的字符串，我们退出函数且不返回任何标记。第 117 行释放锁，允许多个线程使用该函数，即使某个线程被中断。

在退出块中，如果未检测到任何标记，我们将从 inProc 集合中删除 s。这同样是在临界区内完成，该临界区在函数返回时结束。

不过，strtokV3 并非万无一失。如果一个线程使用字符串内部的指针（例如 s+1）调用该函数，入口检查将无法检测到数据共享。进一步

