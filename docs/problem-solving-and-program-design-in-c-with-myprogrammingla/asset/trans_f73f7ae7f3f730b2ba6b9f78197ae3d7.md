

### is_set(set) 算法

- 1. if is_empty(set) /* 简单情况 1 */
- 2. 答案为真。
- 否则 if is_element(初始集合字符, 集合其余部分) /* 简单情况 2 */
- 3. 答案为假。
- 否则
- 4. 答案取决于集合的其余部分是否为有效集合。/* 递归步骤 */

### is_subset(sub, set) 算法

- 1. if is_empty(sub) /* 简单情况 1 */
- 2. 答案为真。
- 否则 if sub 的初始字符不是 set 的元素 /* 简单情况 2 */
- 3. 答案为假。
- 否则
- 4. 答案取决于 sub 的其余部分是否为 set 的子集。/* 递归步骤 */

### set1 和 set2 的并集算法

- 1. if is_empty(set1) /* 简单情况 */
- 2. 结果为 set2。
- 否则 if set1 的初始字符也是 set2 的元素 /* 递归步骤 */
- 3. 结果为 set1 其余部分与 set2 的并集。
- 否则 /* 情况 1 / 情况 2 */
- 4. 结果包括 set1 的初始字符和 set1 其余部分与 set2 的并集。

### print_set(set) 算法

- 1. 输出一个 { 。
- 2. 如果 set 不为空，用逗号分隔打印元素。
- 3. 输出一个 } 。

### print_with_commas(set) 算法

- 1. 如果 set 恰好有一个元素
- 2. 打印它。
- 否则
- 3. 打印初始元素和一个逗号。
- 4. 对 set 的其余部分调用 print_with_commas。

## 实现

我们设计的函数集合中的每个递归函数都引用某个集合的“集合的其余部分”，即除集合第一个字母外的所有字符。在所有这些函数中，这个“集合的其余部分”仅作为输入参数传递——被调用的函数查看它，但不修改它。由于这个特定子字符串包括从子字符串的起始点一直到原字符串的空字符的原字符串的所有字符，我们可以使用 `set[1]` 来引用集合的其余部分。图 9.20 显示了我们对所有集合操作的实现，以及一个演示这些函数的主程序。

你会注意到，形成两个集合并集的函数名为 `set_union`。我们不能使用名称 `union`，因为这是 C 语言中的保留字。在 `set_union` 的实现中，我们不能使用变量 `result` 作为对 `set_union` 调用和对 `sprintf` 调用的输出参数，因为 `sprintf` 不保证如果其输入和输出参数之间有重叠，则结果正确。

### 图 9.20 表示为字符串的集合上的递归集合操作

```c
/*
 * Functions to perform basic operations on sets of characters
 * represented as strings. Note: "Rest of set" is represented as
 * &set[1], which is indeed the address of the rest of the set excluding
 * the first element. This efficient representation, which does not
 * recopy the rest of the set, is an acceptable substring reference in
 * these functions only because the "rest of the set" is always passed
 * strictly as an input argument.
 */

#include <stdio.h>
#include <string.h>
#include <ctype.h>

#define SETSIZE 65 /* 52 uppercase and lowercase letters, 10 digits,
{, }, and '\0' */

#define TRUE 1
#define FALSE 0

int is_empty(const char *set);
int is_element(char ele, const char *set);
int is_set(const char *set);
int is_subset(const char *sub, const char *set);
char *set_union(const char *result, const char *set1, const char *set2);
void print_with_commas(const char *str);
void print_set(const char *set);
char *get_set(char *set);
/*
 * Tries out set operation functions.
 */
int
main(void)
{
  char ele, set_one[SETSIZE], set_two[SETSIZE], set_three[SETSIZE];

  printf("A set is entered as a string of up to %d letters\n",
         SETSIZE - 3);
  printf("and digits enclosed in { } \n");
  printf("(\no duplicate characters)\n");
  printf("For example, {a, b, c} is entered as {abc}\n");

  printf("Enter a set to test validation function> ");
  get_set(set_one);
  putchar('\n');
  print_set(set_one);
  if (is_set(set_one))
    printf(" is a valid set\n");
  else
    printf(" is invalid\n");
  printf("Enter a single character, a space, and a set> ");
  while(isspace(ele = getchar())); /* gets first character after
   whitespace */
  get_set(set_one);
  printf("%c", ele);
  if (is_element(ele, set_one))
    printf("is an element of ");
  else
    printf("is not an element of ");
  print_set(set_one);

  printf("\nEnter two sets to test set_union> ");
  get_set(set_one);
  get_set(set_two);
  printf("\nThe union of ");
  print_set(set_one);
  printf(" and ");
  print_set(set_two);
  printf(" is ");
  print_set(set_union(set_three, set_one, set_two));
  putchar('\n');

  return (0);
}

/*
 * Determines if set is empty. If so, returns 1; if not, returns 0.
 */
int
is_empty(const char *set)
{

return (set[0] == '\0');
}

/*
 * Determines if ele is an element of set.
 */
int
is_element(char ele, /* input - element to look for in set */
const char *set) /* input - set in which to look for ele */
{

int ans;

if (is_empty(set))
ans = FALSE;
else if (set[0] == ele)
ans = TRUE;
else
return (ans);
}

/*
* Determines if string value of set represents a valid set (no duplicate
* elements)
*/
int
is_set (const char *set)
{
    int ans;
    if (is_empty(set))
        ans = TRUE;
    else if (is_element(set[0], &set[1]))
        ans = FALSE;
    else
        ans = is_set(&set[1]);
    return (ans);
}
/*
* Determines if value of sub is a subset of value of set.
*/
int
is_subset(const char *sub, const char *set)
{
    int ans;
    if (is_empty(sub))
        ans = TRUE;
    else if (!is_element(sub[0], set))
        ans = FALSE;
    else
        ans = is_subset(&sub[1], set);
    return (ans);
}
/*
 * Finds the union of set1 and set2.
 *
 * Pre: size of result array is at least SETSIZE;
 * set1 and set2 are valid sets of characters and digits
 */
char *
set_union(char *result, /* output - space in which to store
                             string result */
          const char *set1, /* input - sets whose
                             union is being formed */
          const char *set2)
{
 char temp[SETSIZE]; /* local variable to hold result of call
 to set_union embedded in sprintf call */

 if (is_empty(set1))
 strcpy(result, set2);
 else if (is_element(set1[0], set2))
 set_union(result, &set1[1], set2);
 else
 sprintf(result, "%c%s", set1[0],
 set_union(temp, &set1[1], set2));

 return (result);
}

/*
 * Displays a string so that each pair of characters is separated by a
 * comma and a space.
 */
void
print_with_commas(const char *str)
{
 if (strlen(str) == 1) {
 putchar(str[0]);
 } else {
 printf("%c, ", str[0]);
 print_with_commas(&str[1]);
 }
}

/*
 * Displays a string in standard set notation.
 * e.g. print_set("abc") outputs {a, b, c}
*/
void
print_set(const char *set)
{
    putchar('{');
    if (!is_empty(set))
        print_with_commas(set);
    putchar('}');
}

/*
 * Gets a set input as a string with brackets (e.g., {abc})
 * and strips off the brackets.
 */
char *
get_set(char *set) /* output - set string without brackets {} */
{
    char inset[SETSIZE];

    scanf("%s", inset);
    strncpy(set, &inset[1], strlen(inset) - 2);
    set[strlen(inset) - 2] = '\0';
    return (set);
}
```

## 测试

我们在一组集合函数中添加了一个函数，以便更容易编写用于测试的驱动程序。函数 get_set 获取表示集合的输入字符串，并去除驱动程序要求用户放在输入集合周围的括号 {}。这些括号使用户可以轻松输入空集。

在测试这一组函数时，选择检查边界条件的数据。例如，用有效集合（包括空集）和带有集合字符串中不同部分重复字母的无效集合测试 is_set。对于 is_element，测试位于集合字符串开头的元素、中间的元素、末尾的元素以及不在字符串中的元素。另外，尝试将空集作为第二个参数。对于 is_subset，使用空集作为 sub 和/或 set 进行测试，并尝试 sub 中字母的各种顺序。还要尝试集合相等的情况。在测试 set_union 时，测试相等集合、不相交集合以及元素顺序各异的部分重叠集合。此外，尝试将空集作为第一个参数，然后作为第二个参数；然后使用空集作为两个参数调用 set_union。

