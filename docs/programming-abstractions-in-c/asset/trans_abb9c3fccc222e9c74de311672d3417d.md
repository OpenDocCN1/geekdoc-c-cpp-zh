

## 图 15-8 HashMap 类的实现（续）

```
/*
 * Implementation notes: clear
 *
 * This method frees all the cells to avoid a memory leak.
 */
template <typename KeyType, typename ValueType>
void HashMap<KeyType, ValueType>::clear() {
   for (int i = 0; i < nBuckets; i++) {
      Cell *cp = buckets[i];
      while (cp != NULL) {
         Cell *oldCell = cp;
         cp = cp->link;
         delete oldCell;
      }
   }
   count = 0;
}

/*
 * Implementation notes: put, get, containsKey
 *
 * These methods rely on the findCell method from the hashmappriv.h file.
 */
template <typename KeyType, typename ValueType>
void HashMap<KeyType, ValueType>::put(KeyType key, ValueType value) {
   int bucket = hashCode(key) % nBuckets;
   Cell *cp = findCell(bucket, key);
   if (cp == NULL) {
      cp = new Cell;
      cp->key = key;
      cp->link = buckets[bucket];
      buckets[bucket] = cp;
      count++;
   }
   cp->value = value;
}

template <typename KeyType, typename ValueType>
ValueType HashMap<KeyType, ValueType>::get(KeyType key) {
   int bucket = hashCode(key) % nBuckets;
   Cell *cp = findCell(bucket, key);
   if (cp == NULL) error("get: no value for key");
   return cp->value;
}

template <typename KeyType, typename ValueType>
bool HashMap<KeyType, ValueType>::containsKey(KeyType key) {
   int bucket = hashCode(key) % nBuckets;
   return findCell(bucket, key) != NULL;
}

#endif
```

## 为字符串定义哈希函数

虽然图 15-8 定义了 `HashMap` 类中方法的实现，但它不包括位于哈希算法核心的 `hashCode` 函数。`hashCode` 函数——或者更准确地说，针对每种可能键类型的一组重载 `hashCode` 函数——并未定义为 `HashMap` 类的方法，而是作为一个自由函数出现。因此，这些函数的原型和实现将分布在 `hashmap.h` 和 `hashmap.cpp` 文件中，就像你自第 2 章以来编写的库一样。

虽然哈希函数通常很短，但它们往往微妙且初次阅读时难以理解。`HashMap` 类中用于字符串的哈希函数由芝加哥大学数学教授 Daniel J. Bernstein 开发，形式如下：

```
const int HASH_SEED = 5381;
const int HASH_MULTIPLIER = 33;
const int HASH_MASK = unsigned(-1) >> 1;

int hashCode(string str) {
    unsigned hash = HASH_SEED;
    int n = str.length();
    for (int i = 0; i < n; i++) {
        hash = HASH_MULTIPLIER * hash + str[i];
    }
    return int(hash & HASH_MASK);
}
```

任何特定库中用于字符串的哈希函数大概不会完全像这个一样，但大多数实现的结构大致相同。在此实现中，代码遍历键中的每个字符，更新存储在局部变量 `hash` 中的值，该变量声明为 `unsigned` 整数并初始化为看似随机的常量 5381。在每个循环周期中，`hashCode` 函数将 `hash` 的先前值乘以一个名为 `HASH_MULTIPLIER` 的常量，然后加上当前字符的 ASCII 值。循环结束时，结果并非简单地是 `hash` 的值，而是通过一个看起来相当奇怪的表达式计算得出的：

```
int(hash & HASH_MASK)
```

鉴于如此短的函数中存在大量令人困惑的代码，你完全有理由认为 `hashCode` 函数的细节不值得深入理解。所有这些复杂性的目的在于确保，给定一组特定的键时，`hashCode` 函数的结果尽可能不可预测。函数如何做到这一点的细节，虽然作为理论问题本身很有趣，但对 HashMap 类的客户端来说并非当务之急。然而，选择合适的 hashCode 函数会对实现的效率产生显著影响。

要了解 hashCode 函数的设计如何影响效率，请考虑如果使用以下更简单的实现会发生什么：

```
int hashCode(string str) {
   int hash = 0;
   int n = str.length();
   for (int i = 0; i < n; i++) {
      hash += str[i];
   }
   return hash;
}
```

![](img/0b1a45d6f24e03accf8c3b950de16661_681_0.png)

这段代码要易懂得多。它所做的只是将字符串中字符的 ASCII 码相加，除非字符串非常长，否则结果将是一个非负整数。除了长字符串可能导致整数溢出并产生负结果（这证明了包含错误符号的合理性）之外，以这种方式编写 hashCode 很可能会导致表中发生冲突，如果键碰巧落入某些模式。将 ASCII 值相加的策略意味着，任何字母彼此互为排列的键也会发生冲突。因此，cat 和 act 将散列到同一个桶。键 a3、b2 和 c1 也是如此。如果你在编译器的上下文中使用这个哈希表，符合此类模式的变量名最终都会散列到同一个桶中。

以使 hashCode 函数的代码更加晦涩为代价，你可以降低相似键发生冲突的可能性。然而，要弄清楚如何设计这样的函数，需要相当高级的计算机科学理论知识。大多数 hashCode 函数的实现使用与第 2 章中讨论的生成伪随机数的技术相似的技术。在两个领域，结果难以预测都很重要。在哈希表中，这种不可预测性的后果是，程序员选择的键不太可能表现出比随机机会所预期的更高的冲突水平。

尽管仔细选择哈希函数可以减少冲突数量并从而提高性能，但重要的是要认识到，算法的正确性不受冲突率的影响。唯一的要求是哈希函数必须返回一个非负整数。如果它这样做，即使哈希函数始终返回 0，映射实现仍然可以工作。在这种情况下，每个键最终都会结束在附加到桶 #0 的链中。使用此类哈希函数的程序运行会很慢，因为每个键都链接到同一条链中，但它们仍然会给出正确的结果。

## 确定桶的数量

尽管哈希函数的设计很重要，但很明显，冲突的可能性也取决于桶的数量。如果数量较小，冲突发生得更频繁。特别是，如果哈希表中的条目数多于桶的数量，冲突是不可避免的。冲突影响哈希表策略的性能，因为它们迫使 put 和 get 搜索更长的链。随着哈希表填满，冲突数量上升，从而降低了哈希表的性能。

重要的是要记住，使用哈希表的目的是优化 put 和 get 方法，使它们在常数时间内运行，至少在平均情况下是这样。为了实现这一目标，重要的是从每个桶中延伸出的链表链保持较短。为此，你需要使桶的数量相对于条目数量保持相对较大。假设哈希函数能很好地将键均匀地分布到各个桶中，每个桶链的平均长度由以下公式给出：

```
\lambda = \frac{N_{entries}}{N_{buckets}}
```

例如，如果表中的条目总数是桶数量的三倍，则平均链将包含三个条目，这反过来意味着平均需要进行三次字符串比较才能找到一个键。值 \lambda 称为哈希表的装载因子。

为了获得良好的性能，你需要确保 \lambda 的值保持较小。虽然数学细节超出了本文的范围，但保持装载因子在 0.7 或以下意味着在 HashMap 中查找键的平均成本是 O(1)。较小的装载因子意味着哈希表数组中会有大量空桶，这会浪费一定的空间。哈希表是时空权衡的一个很好的示例，该概念在第 13 章中介绍。通过增加哈希表使用的空间，你可以提高性能，但将装载因子降低到 0.7 阈值以下几乎没有优势。

除非 HashMap 类是为预先知道键数量的特定应用而设计的，否则无法选择一个对所有客户端都有效的 nBuckets 值。如果客户端不断向映射中输入越来越多的条目，性能最终会下降。如果你想保持良好的性能，最好的方法是允许实现增加

