
另请参见第 620 页的示例。它演示了用于合并有序序列的各种算法之间的区别。

## 处理两个有序集合的并集

```
OutputIterator
set_union (InputIterator source1Beg, InputIterator source1End,
           InputIterator source2Beg, InputIterator source2End,
           OutputIterator destBeg)
```

```
OutputIterator
set_union (InputIterator source1Beg, InputIterator source1End,
           InputIterator source2Beg, InputIterator source2End,
           OutputIterator destBeg, BinaryPredicate op)
```

- 两种形式都合并有序源范围 [source1Beg, source1End) 和 [source2Beg, source2End) 的元素，使得从 destBeg 开始的目标范围包含第一个源范围、第二个源范围或两者中都存在的所有元素。例如，
  ```
  1 2 2 4 6 7 7 9
  and
  2 2 2 3 6 6 8 9
  results in
  1 2 2 2 3 4 6 6 7 7 8 9
  ```
- 目标范围中的所有元素均按排序顺序排列。
- 同时存在于两个范围中的元素在并集范围中仅出现一次。但是，如果元素在其中一个源范围中出现多次，则可能存在重复项。目标范围中相等元素的出现次数是两个源范围中出现次数的最大值。
- 两种形式都返回目标范围中最后一个复制元素之后的位置（即第一个未被覆盖的元素）。
- op 是用作排序条件的可选二元谓词：
  op(elem1, elem2)
- 不会修改源范围。
- 调用者必须确保在进入时，范围已根据排序条件排序。
- 调用者必须确保目标范围足够大，或使用插入迭代器。
- 目标范围不应与源范围重叠。
- 要获取两个源范围的所有元素而不删除同时存在于两个范围中的元素，请使用 merge()（另请参见第 614 页）。
- 复杂度：线性（最多 2*(numElems1+numElems2) - 1 次比较）。

另请参见第 620 页，了解 set_union() 的使用示例。该示例还演示了它与其他合并两个有序序列元素的算法之间的区别。

## 处理两个有序集合的交集

```
OutputIterator
set_intersection (InputIterator source1Beg, InputIterator source1End,
      InputIterator source2Beg, InputIterator source2End,
      OutputIterator destBeg)
```

```
OutputIterator
set_intersection (InputIterator source1Beg, InputIterator source1End,
      InputIterator source2Beg, InputIterator source2End,
      OutputIterator destBeg, BinaryPredicate op)
```

- 两种形式都合并有序源范围 [source1Beg,source1End) 和 [source2Beg,source2End) 的元素，使得从 destBeg 开始的目标范围包含同时存在于两个源范围中的所有元素。例如，对以下内容调用 set_intersection()：
  ```
  1 2 2 4 6 7 7 9
  and
  1 2 2 3 6 6 8 9
  results in
  2 2 6 9
  ```
- 目标范围中的所有元素均按排序顺序排列。
- 如果元素在两个源范围中都出现多次，则可能存在重复项。目标范围中相等元素的出现次数是两个源范围中出现次数的最小值。
- 两种形式都返回目标范围中最后一个合并元素之后的位置。
- op 是用作排序条件的可选二元谓词：op(elem1,elem2)
- 不会修改源范围。
- 调用者必须确保在进入时，范围已根据排序条件排序。
- 调用者必须确保目标范围足够大，或使用插入迭代器。
- 目标范围不应与源范围重叠。
- 复杂度：线性（最多 2*(numElems1+numElems2) - 1 次比较）。

另请参见第 620 页，了解 set_intersection() 的使用示例。该示例还演示了它与其他合并两个有序序列元素的算法之间的区别。

## 处理两个有序集合的差集

```
OutputIterator
set_difference (InputIterator source1Beg, InputIterator source1End,
                InputIterator source2Beg, InputIterator source2End,
                OutputIterator destBeg)
```

```
OutputIterator
set_difference (InputIterator source1Beg, InputIterator source1End,
                InputIterator source2Beg, InputIterator source2End,
                OutputIterator destBeg, BinaryPredicate op)
```

- 两种形式都合并有序源范围 [source1Beg,source1End) 和 [source2Beg,source2End) 的元素，使得从 destBeg 开始的目标范围包含存在于第一个源范围但不存在于第二个源范围中的所有元素。例如，调用
  ```
  1 2 2 4 6 7 7 7
  and
  2 2 2 3 6 6 8 9
  results in
  1 4 7 7
  ```
- 目标范围中的所有元素均按排序顺序排列。
- 如果元素在第一个源范围中出现多次，则可能存在重复项。目标范围中相等元素的出现次数是其在第一个源范围中的出现次数减去在第二个源范围中的出现次数的差值。如果第二个源范围中的出现次数更多，则目标范围中的出现次数为零。
- 两种形式都返回目标范围中最后一个合并元素之后的位置。
- op 是用作排序条件的可选二元谓词：
  op(elem1, elem2)
- 不会修改源范围。
- 调用者必须确保在进入时，范围已根据排序条件排序。
- 调用者必须确保目标范围足够大，或使用插入迭代器。
- 目标范围不应与源范围重叠。
- 复杂度：线性（最多 2*(numElems1+numElems2) - 1 次比较）。

另请参见第 620 页，了解 set_difference() 的使用示例。该示例还演示了它与其他合并两个有序序列元素的算法之间的区别。

```
OutputIterator set_symmetric_difference (InputIterator source1Beg, InputIterator source1End,
InputIterator source2Beg, InputIterator source2End,
OutputIterator destBeg)
```

```
OutputIterator set_symmetric_difference (InputIterator source1Beg, InputIterator source1End,
InputIterator source2Beg, InputIterator source2End,
OutputIterator destBeg, BinaryPredicate op)
```

- 两种形式都合并有序源范围 [source1Beg,source1End) 和 [source2Beg,source2End) 的元素，使得从 destBeg 开始的目标范围包含存在于第一个源范围或第二个源范围中但不同时存在于两个范围中的所有元素。例如，对以下内容调用 set_symmetric_difference()：
  ```
  1 2 2 4 6 7 7 9
  and
  2 2 2 3 6 6 8 9
  results in
  1 2 3 4 6 7 7 8
  ```
- 目标范围中的所有元素均按排序顺序排列。
- 如果元素在其中一个源范围中出现多次，则可能存在重复项。目标范围中相等元素的出现次数是其在源范围中出现次数的差值。
- 两种形式都返回目标范围中最后一个合并元素之后的位置。
- op 是用作排序条件的可选二元谓词：
  op(elem1, elem2)
- 不会修改源范围。
- 调用者必须确保在进入时，范围已根据排序条件排序。
- 调用者必须确保目标范围足够大，或使用插入迭代器。
- 目标范围不应与源范围重叠。
- 复杂度：线性（最多 2*(numElems1+numElems2) - 1 次比较）。

请参见以下小节，了解 set_symmetric_difference() 的使用示例。该示例还演示了它与其他合并两个有序序列元素的算法之间的区别。
