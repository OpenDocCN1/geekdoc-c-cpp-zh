

```
print "Query returned no result\n";
}
else
}
print "Most recently born president: $first_name $last_name ($birth)\n;
}
```

### 8.2.5.4 使用完整结果集

当你使用获取循环时，DBI 不提供按循环返回顺序以外的任何顺序处理行的方法。另外，在获取一行后，除非你采取措施将其保留在内存中，否则前一行就会丢失。这些行为并不总是可取的。例如，如果你需要多次遍历行以执行统计计算，它们就不合适。（也许你想先遍历一次结果集以评估数据的一些一般数值特征，然后再逐行进行更具体的分析。）

有几种不同的方法可以将结果集作为一个整体来访问。你可以执行常规的获取循环并在获取时保存每一行，也可以使用一次性返回整个结果集的方法。无论哪种方式，你最终都会得到一个矩阵，其中包含结果集中每一行的一行，以及你选择的同样数量的列。然后，你可以按任意顺序、任意次数处理矩阵的元素。下面的讨论将介绍这两种方法。

使用获取循环捕获结果集的一种方法是使用 fetchrow_array() 并保存对行的引用数组。以下代码与 dump_members.pl 中的获取并打印循环做同样的事情，只不过它保存所有行，然后打印矩阵。它说明了如何确定矩阵中的行数和列数，以及如何访问矩阵的单个成员：

```
my @matrix = (); # array of array references
while (my $ary = $sth->fetchrow_array()) # fetch each row
{
push (@matrix, [ @ary ]); # save reference to just-fetched row
}

# determine dimensions of matrix
my $rows = scalar (@matrix);
my $cols = ($rows == 0 ? 0 : scalar (@{$matrix[0]}));
for (my $i = 0; $i < $rows; $i++) # print each row
{
my $delim = "";
for (my $j = 0; $j < $cols; $j++)
{
$matrix[$i][$j] = "" if !defined ($matrix[$i][$j]); # NULL value?
print $delim, $matrix[$i][$j];
$delim = ",";
}
print "\n";
}
```

在检查矩阵的维度时，必须先确定行数，因为列数的计算取决于矩阵是否为空。如果 $rows 为 0，则矩阵为空，$cols 也变为 0。否则，列数可以计算为第一行中的元素数量，使用语法 @{$matrix[0]} 将整行作为一个整体来访问。

前面的示例将每一行作为数组获取，然后保存对它的引用。你可能会认为，调用 fetchrow_arrayref() 来直接检索行引用会更高效：

```
my @matrix = (); # array of array references
while (my $ary_ref = $sth->fetchrow_arrayref())
{
 push (@matrix, $ary_ref); # save reference to just-fetched row
}
```

这行不通，因为 fetchrow_arrayref() 会重用引用所指向的数组。生成的矩阵是一个引用数组，每个引用都指向同一行——即最后检索到的行。因此，如果你想通过逐行获取来构建矩阵，请使用 fetchrow_array() 而不是 fetchrow_arrayref()。

作为使用获取循环的替代方案，调用返回整个结果集的 DBI 方法之一。例如，fetchall_arrayref() 返回对引用数组的引用，每个引用都指向结果集中一行的内容。（这有点绕；它意味着返回值是对矩阵的引用。）要使用 fetchall_arrayref()，请调用 prepare() 和 execute()，然后像这样检索结果：

```
# fetch all rows as a reference to an array of references
my $matrix_ref = $sth->fetchall_arrayref();

# determine dimensions of matrix
my $rows = (!defined ($matrix_ref) ? 0 : scalar (@{$matrix_ref}));
my $cols = ($rows == 0 ? 0 : scalar (@{$matrix_ref->[0]}));
for (my $i = 0; $i < $rows; $i++) # print each row
{
 my $delim = "";
 for (my $j = 0; $j < $cols; $j++)
 {
 $matrix_ref->[$i][$j] = "" if !defined ($matrix_ref->[$i][$j]); # NULL?
 print $delim, $matrix_ref->[$i][$j];
 $delim = ",";
 }
 print "\n";
}
```

如果结果集为空，fetchall_arrayref() 返回对空数组的引用。如果发生错误，结果为 undef，因此如果你未启用 RaiseError，则必须在开始使用前检查返回值。

行数和列数由矩阵是否为空决定。如果你想将矩阵的整行 $i 作为数组访问，请使用语法 @{$matrix_ref->[$i]}；

使用 fetchall_arrayref() 检索结果集当然比编写行获取循环更简单，尽管访问数组元素的语法有点棘手。一个与 fetchall_arrayref() 类似但做更多工作的方法是 selectall_arrayref()。此方法为你执行完整的 prepare()、execute()、获取循环序列。要使用 selectall_arrayref()，请使用数据库句柄将你的语句直接传递给它：

```
# fetch all rows as a reference to an array of references
my $matrix_ref = $dbh->selectall_arrayref($stmt);

# determine dimensions of matrix
my $rows = (!defined ($matrix_ref) ? 0 : scalar (@{$matrix_ref}));
my $cols = ($rows == 0 ? 0 : scalar (@{$matrix_ref->[0]}));
for (my $i = 0; $i < $rows; $i++) { # print each row
    my $delim = "";
    for (my $j = 0; $j < $cols; $j++) {
        $matrix_ref->[$i][$j] = "" if !defined ($matrix_ref->[$i][$j]); # NULL?
        print $delim, $matrix_ref->[$i][$j];
        $delim = ",";
    }
    print "\n";
}
```

### 8.2.5.5 检查 NULL 值

从数据库检索信息时，你可能需要区分列值为 NULL 的情况与值为零或空字符串的情况。这很容易做到，因为 DBI 将 NULL 列值作为 undef 返回。但是，你必须确保使用正确的测试。如果你尝试以下代码片段，它会三次都打印 "false."：

```
$col_val = undef; if (!$col_val) { print "false.\n"; }
$col_val = 0;   if (!$col_val) { print "false.\n"; }
$col_val = ""; if (!$col_val) { print "false\n"; }
```

这表明测试形式无法区分 undef、0 和空字符串。下一个片段对两个测试都打印 "false!"，表明该测试无法区分 undef 和空字符串：

```
$col_val = undef; if (!$col_val) { print "false\n"; }
$col_val = ""; if ($col_val eq "") { print "false\n"; }
```

此片段打印相同的输出，表明第二个测试无法区分 0 和空字符串：

```
$col_val = "";
if ($col_val eq "") { print "false\n"; }
if ($col_val == 0) { print "false\n"; }
```

要区分 undef（NULL）列值和非 undef 值，请使用 defined()。在知道某个值不表示 NULL 后，你可以使用适当的测试来区分其他类型的值。例如：

```
if (!defined($col_val)) { print "NULL\n"; }
elsif ($col_val eq "") { print "empty string\n"; }
elsif ($col_val == 0) { print "zero\n"; }
else { print "other\n"; }
```

按正确顺序执行测试很重要，因为如果 $col_val 是空字符串，第二个和第三个比较都为真。如果你反转这些比较的顺序，你会错误地将空字符串解释为零。

## 8.2.6 在语句字符串中引用特殊字符

迄今为止，我们以最基本的方式构建语句，使用简单的带引号字符串。当你的带引号字符串包含带引号值时，这会在 Perl 词法级别引起问题。当你想要插入或选择包含引号、反斜杠或二进制数据的值时，也可能在 SQL 级别遇到问题。如果你将语句指定为 Perl 带引号字符串，则必须转义语句字符串本身中出现的任何引用字符：

```
$stmt = 'INSERT INTO absence VALUES(14,\'2008-09-16\')';
$stmt = "INSERT INTO absence VALUES(14,\"2008-09-16\")";
```

Perl 和 MySQL 都允许使用单引号或双引号来引用字符串，因此你有时可以通过混合引号字符来避免转义：

```
$stmt = 'INSERT INTO absence VALUES(14,\"2008-09-16\")';
$stmt = "INSERT INTO absence VALUES(14,'2008-09-16')";
```

