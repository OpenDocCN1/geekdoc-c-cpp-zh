

数组元素可以打印，也可以嵌入到解释型字符串中。当将数组元素嵌入到解释型字符串时，必须在整个表达式周围使用 {} 花括号。例如，要打印前一个示例中定义的 `$autobots` 数组的第二个元素，可以编写如 Example 5.56 所示的代码。同样的表示法也可用于嵌入字符串变量的单个字母，因为字符串索引使用与数组索引相同的方括号。

```
print "My favorite robot is ${autobots[1]}\n";  # Bumblebee
```

### 示例 5.56 嵌入字符串中的数组元素

## 数组函数

如果尝试打印数组的全部内容，将打印单词 "Array"。更可能的是，你想打印数组元素的值。要生成此类输出，请使用 `print_r` 函数，它接受一个数组作为参数并将其元素作为输出打印。以下示例演示了 `print_r`，将其输出包装在 `pre` 元素中以保留其格式：

```
<pre>
<?php
print_r($autobots);
?>
</pre>
```

```
Array:
(
    [0] => Optimus
    [1] => Bumblebee
    [2] => Jazz
    [3] => Ratchet
)
```

`print_r` 函数是用于检查和操作数组内容的众多内置数组函数之一。其中一些最有用的函数在表 5.22 中显示，示例 5.57 演示了几个函数的用法。最常用的数组函数之一是 `count`，它接受一个数组作为参数并返回数组中的元素数量。

```
$tas = array("MD", "BH", "KK", "HM", "jp");
for ($i = 0; $i < count($tas); $i++) {
    $tas[$i] = strtolower($tas[$i]);
}
# ( "md", "bh", "kk", "hm", "jp" )
$first = array_shift($tas);
# ( "bh", "kk", "hm", "jp" )
array_pop($tas);
# ( "bh", "kk", "hm" )
array_push($tas, "ms");
# ( "bh", "kk", "hm", "ms" )
array_reverse($tas);
# ( "ms", "hm", "kk", "bh" )
sort($tas);
# ( "bh", "hm", "kk", "ms" )
$best = array_slice($tas, 1, 2);
# ( "hm", "kk" )
```

### 示例 5.57 使用数组函数

如示例 5.57 所示，使用 `array_push`、`array_pop`、`array_shift` 和 `array_unshift` 函数相对容易地在数组的开头和结尾添加和删除元素。删除特定索引处的元素则不太直观。你可以使用 `array_splice` 函数，它接受你的数组、起始索引、长度以及要放置的项目列表。如果不提供任何替换项目列表，则该范围将被替换为空。示例 5.58 演示了这种惯用法。

| 函数 | 描述 |
| :--- | :--- |
| array_diff(a1, a2, ...) | 仅包含在 a1 中找到的元素的数组 |
| array_fill(start, length, val) | 创建包含特定值多个副本的数组 |
| array_filter(a, f) | 根据给定函数过滤元素 |
| array_flip(a) | 新数组，其中键和值互换 |
| array_intersect(a1, a2, ...) | 包含在所有其他数组中找到的元素的数组 |
| array_key_exists(key, a) | 如果给定键索引在数组中找到，则返回 TRUE |
| array_map(f, a) | 将给定函数应用于所有元素 |
| array_merge(a1, a2, ...) | 包含在其他数组中找到的元素并集的数组 |
| array_product(a) | 乘以所有元素并返回乘积 |
| array_push(a, val), array_pop(a) | 从数组尾部添加/删除元素（用于将数组作为堆栈） |
| array_unshift(a, val), array_shift(a) | 从数组前部添加/删除元素（用于将数组作为列表或队列） |
| array_rand(a), array_rand(a, count) | 返回一个或多个随机选择的索引 |
| array_reduce(a, f, init) | 使用连接函数合并数组的值 |
| array_reverse(a) | 反转数组中元素的顺序并返回结果 |
| array_search(val, a) | 返回 val 首次找到的索引，或返回 FALSE |
| array_slice(a, start, len) | 仅返回给定索引的子数组 |
| array_splice(a, i, len, a2) | 用 a2 替换 a 中索引 i 处的 len 个元素 |
| array_sum(a) | 添加所有元素并返回总和 |
| array_unique(a) | 返回没有重复值的新数组 |
| count(a) | 返回数组中的元素数量 |
| explode(delim, s), implode(delim, a) | 将字符串拆分为数组并将其重新组合 |
| in_array(val, a) | 如果找到给定值，则返回 TRUE |
| list($var1, $var2, ...) | 将数组内容解包到变量中 |
| range(start, end) range(start, end, step) | 创建从 start 到 end 的数字数组，步长为 step |
| rsort(a) | 将数组原地降序排序 |
| shuffle(a) | 将元素重新排列为随机顺序，原地进行 |
| sort(a) | 将数组原地升序排序 |
| usort(a, f) | 根据给定函数对数组元素进行排序 |

该示例还展示了 unset 方法的用法，该方法会强制从数组中删除单个索引。然而，与 array_splice 不同，这不会将其他元素移动以覆盖被删除元素的索引。相反，它实际上在数组中留下了一个空洞，在空出的索引处没有元素。请注意在输出中，第二个 print_r 输出文本在索引 [0] 和 [2] 处有元素，但在 [1] 处没有；这很奇怪。这通常不是你想要的，因此我们建议使用 array_splice。

```
<pre>
<?php
$grades = array(50, 60, 70, 80, 90, 100);

# removal 1: splice (replaces a range with nothing) (recommended)
array_splice($grades, 2, 3);
print "grades array contains " . count($grades) . " elements.\n";
print_r($grades);

# removal 2: unsetting an element (makes a hole in the array)
unset($grades[1]);
print "grades array contains " . count($grades) . " elements.\n";
print_r($grades);
?>
</pre>
```

grades array contains 3 elements.
Array
(
    [0] => 50
    [1] => 60
    [2] => 100
)

grades array contains 2 elements.
Array
(
    [0] => 50
    [2] => 100
)

### 示例 5.58 从数组中删除元素

字符串可以拆分或标记为数组，例如将“hello how are you”转换为数组（“hello”, “how”, “are”, “you”）以及反之。内置的 explode 和 implode 函数分别将字符串拆分为数组，并将数组合并为统一字符串。示例 5.59 显示语法，示例 5.60 演示了两个函数的用法。

```
$array = explode(delimiter, string);
$string = implode(delimiter, array);
```

### 示例 5.59 字符串拆分/合并的语法模板

```
$s = "UM CSE 190 M";
$a = explode(" ", $s);    # ("UM", "CSE", "190", "M")
$s2 = implode("...", $a); # "UM...CSE...190...M"
```

### 示例 5.60 字符串拆分/合并

PHP 是为复杂文本处理而构建的。对于更复杂的字符串拆分和搜索，稍后我们将使用一种称为正则表达式的功能。

还有另一个我们想简要提及的有用数组函数，称为 list。list 函数接受一组变量名作为参数，通常用于赋值（=）语句的左侧，右侧是一个数组。list 调用用于将右侧数组的内容解包到左侧的变量中。示例 5.61 中的代码演示了 list 函数。当你处理数组但希望为其每个元素命名以便在程序后面引用时，这很有用。我们将在本章的案例研究中使用此函数。

```php
$stooges = array("larry", "moe", "curly");
list($l, $m, $c) = $stooges; # $l = "larry", $m = "moe", $c = "curly"
```

### 示例 5.61 使用 list 函数解包数组

## 5.4.4 foreach 循环

可以使用 for 循环和索引变量来访问数组的内容，以引用每个元素。例如，示例 5.62 中的 array_max 函数接受一个数组作为参数并返回数组中最大的整数值。

```php
function array_max($a) {
    $largest = $a[0];
    for ($i = 0; $i < count($a); $i++) {
        $largest = max($largest, $a[$i]);
    }
    return $largest;
}
```

### 示例 5.62 使用 for 循环遍历数组

由于像上面这样的数组遍历循环非常常见，PHP 有一种专门用于遍历数组的特殊循环。foreach 循环是遍历数组中每个元素的便捷方式，它将每个元素存储到临时变量中，而不是通过索引访问。示例 5.63 显示了一般语法。示例 5.64 包含使用 foreach 循环重写的 array_max 函数。

```php
foreach ($array as $element) {
    statements;
}
```

### 示例 5.63 foreach 循环的语法模板

```php
function array_max($a) {
    $largest = $a[0];
    foreach ($a as $num) {
        $largest = max($largest, $num);
    }
    return $largest;
}
```

### 示例 5.64 使用 foreach 循环遍历数组

foreach 很有用，而且比经典的 for 循环更悦目，但它确实有局限性。例如，不能使用 foreach 循环来修改元素，因为迭代期间使用的变量只是它所代表的实际数组元素的副本。在上面的代码中，如果我们尝试调整 $num 的值，它将更改 $num 的值，但不会更改数组中对应实际元素的值。

在数组具有非连续索引的情况下，foreach 循环也比 for 循环更易于使用，例如示例 5.55 中的 $autobots 数组。

