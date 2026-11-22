


### 图 7.4 函数 fill_array

```
/*
 * Sets all elements of its array parameter to in_value.
 * Pre: n and in_value are defined.
 * Post: list[i] = in_value, for 0 <= i < n.
 */
void
fill_array(int list[], /* output - list of n integers */
 int n, /* input - number of list elements */
 int in_value) /* input - initial value */
{
 int i; /* array subscript and loop control */

 for (i = 0; i < n; ++i)
 list[i] = in_value;
}
```

在函数 fill_array 中，数组参数声明为

```
int list[]
```

请注意，参数声明并未指明 list[] 中有多少个元素。因为 C 不会在内存中为实际数组的副本分配空间，编译器不需要知道数组参数的大小。事实上，由于我们未提供大小，我们有灵活性向函数传递任意数量整数的数组。

## 数组参数的参数对应

要调用函数 fill_array，必须指定实际数组参数、数组元素的数量以及要存储在数组中的值。如果 y 是一个包含十个 int 类型元素的数组，函数调用

```
fill_array(y, 10, num);
```

将 num 的值存储在数组 y 的十个元素中。如果 x 是一个包含五个 int 类型值的数组，语句

```
fill_array(x, 5, 1);
```

会导致函数 fill_array 将 1 存储在数组 x 的所有元素中。

图 7.5 显示了在函数调用

```
fill_array(x, 5, 1);
```

返回之前的数据区。

### 图 7.5 从 fill_array (x, 5, 1) 返回前的数据区

![](img/944e01ebbdc28f505e9d5f582696b394_412_0.png)

请注意，C 将 int 类型变量 x[0] 的地址存储在 list 中。事实上，调用 fill_array(&x[0], 5, 1) 将与上述调用完全相同地执行。然而，此调用可能会导致代码读者预期 fill_array 可能仅将数组元素 x[0] 用作输出参数。为提高可读性，当你调用处理数组所代表列表的函数时，应使用数组名（不带下标）。

## 在形式参数列表中使用 *list 而非 list[]

在函数 fill_array 的声明中，我们可以使用以下任一参数声明：

```
int list[]
int *list
```

第一种告诉我们实际参数是一个数组。然而，因为 C 使用指针实现数组，第二种声明对于整型数组参数同样有效。在本教材中，我们通常使用第一种形式来声明表示数组的参数，将第二种形式保留用于表示简单输出参数。然而，你应当牢记，形式参数类型为 type1 *param 与实际参数为 type1 值的数组兼容。

## 作为输入参数的数组

ANSI C 提供了一个限定符，我们可以将其包含在数组形式参数的声明中，以通知 C 编译器该数组仅作为函数的输入，且函数不打算修改该数组。限定符 const 允许编译器将函数内尝试更改数组元素的任何行为标记为错误。

示例 7.8 图 7.6 中的函数 get_max 可用于查找数组中的最大值。它将变量 list 用作数组输入参数。如果 x 是一个包含五个 int 类型值的数组，语句 x_large = get_max(x, 5); 会导致函数 get_max 在数组 x 中查找其最大元素；该值被返回并存储在 x_large 中。如图 7.5 中所示的对函数 fill_array 的调用，形式参数 list 实际上包含 int 类型变量 x[0] 的地址。

### 图 7.6 查找数组中最大元素的函数

```
/*
 * Returns the largest of the first n values in array list
 *
 * Pre: First n elements of array list are defined and n > 0
 */
int
get_max(const int list[], /* input - list of n integers */
        int   n)    /* input - number of list elements to examine */
{
   int i,
       cur_large;   /* largest value so far */
   /* Initial array element is largest so far. */
   cur_large = list[0];
   /* Compare each remaining list element to the largest so far;
      save the larger */
   for (i = 1; i < n; ++i)
      if (list[i] > cur_large)
         cur_large = list[i];
   return (cur_large);
}
```

## 数组输入参数

```
SYNTAX: const element-type array-name []
or
const element-type *array-name

EXAMPLE:
int
get_min_sub(const double data[], /* input - array of numbers */
int data_size) /* input - number of elements */
{
int i,
small_sub; /* subscript of smallest value so far */
small_sub = 0; /* Assume first element is smallest. */
for (i = 1; i < data_size; ++i)
if (data[i] < data[small_sub])
small_sub = i;
return (small_sub);
}
```

解释：在形式参数列表中，保留字 const 表明所声明的数组变量严格作为输入参数，不会被函数修改。这一事实很重要，因为所声明形式参数的值将是实际参数数组的地址；如果省略 const，则可能修改参数。数组元素的数据类型由 element-type 指示。array_name 后面的 [] 表示相应的实际参数将是一个数组。在函数调用时，实际存储在形式参数中的值是实际参数数组首元素的地址。由于此值是指向用于存储 element-type 类型值的位置的指针，第二种语法选项与第一种等效。

## 返回数组结果

在 C 中，函数的返回类型不能是数组；因此，定义图 7.7 所示类型的函数需要使用输出参数将结果数组发送回调用模块。

在第 6.2 节中，我们看到当使用简单输出参数时，调用函数必须声明变量，以便函数子程序将其结果存储其中。同样，返回数组结果的函数依赖于其调用者提供一个数组变量，以便存储结果。我们已经见过一个带有数组输出参数的函数示例（图 7.4 中的函数 fill_array）。下一个示例展示了一个具有两个输入数组参数和一个输出数组参数的函数，该输出参数返回数组结果。

示例 7.9 图 7.8 中的函数 add_arrays 将两个数组相加。数组 ar1 和 ar2 的和定义为 arsum，使得对于每个下标 i，arsum[i] 等于 ar1[i] + ar2[i]。最后一个参数 n 指定要对多少个对应元素求和。

### 图 7.7 计算数组结果的函数图

![](img/944e01ebbdc28f505e9d5f582696b394_415_0.png)

### 图 7.8 相加两个数组的函数

```
/*
 * Adds corresponding elements of arrays ar1 and ar2, storing the result in
 * arsum. Processes first n elements only.
 * Pre: First n elements of ar1 and ar2 are defined. arsum's corresponding
 * actual argument has a declared size >= n (n >= 0)
 */
void
add_arrays(const double ar1[], /* input - */
           const double ar2[], /* arrays being added */
           double arsum[], /* output - sum of corresponding elements of ar1 and ar2 */
           int n) /* input - number of element pairs summed */
{
   int i;

   /* Adds corresponding elements of ar1 and ar2 */
   for (i = 0; i < n; ++i)
      arsum[i] = ar1[i] + ar2[i];
}
```

形式参数列表声明

```
const double ar1[],
const double ar2[],
double arsum[],
int     n
```

表明形式参数 ar1、ar2 和 arsum 是指向实际参数数组的指针，这些数组的元素为 double 类型，且 ar1 和 ar2 严格作为输入参数，n 也是如此。只要满足初始块注释中所述的前提条件，该函数可以处理任意大小的 double 数组。

如果我们假设调用函数已声明三个五元素数组 x、y 和 x_plus_y，并已用数据填充 x 和 y，则调用

```
add_arrays(x, y, x_plus_y, 5);
```

将导致图 7.9 所示的内存布局。

### 图 7.9 add_arrays(x, y, x_plus_y, 5) 的函数数据区

![](img/944e01ebbdc28f505e9d5f582696b394_416_0.png)

