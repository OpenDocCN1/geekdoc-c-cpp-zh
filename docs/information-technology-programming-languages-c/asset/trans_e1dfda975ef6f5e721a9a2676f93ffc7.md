

## 31.12 正则表达式迭代器 [re.iter]

### 31.12.1 类模板 regex_iterator [re.regiter]

类模板 regex_iterator 是一个迭代器适配器。它通过枚举序列中所有正则表达式出现的位置，为现有迭代器序列提供一种新的视图。regex_iterator 使用 regex_search 在其构造所基于的序列中查找连续的正则表达式匹配。迭代器构造后，以及每次使用 operator++ 时，迭代器都会查找并存储一个 match_results<BidirectionalIterator> 类型的值。如果到达序列末尾（regex_search 返回 false），迭代器将变为等于末尾迭代器值。默认构造函数构造一个末尾迭代器对象，这是唯一可用作结束条件的合法迭代器。在末尾迭代器上使用 operator* 的结果未定义。对于任何其他迭代器值，将返回 const match_results<BidirectionalIterator>&。在末尾迭代器上使用 operator-> 的结果未定义。对于任何其他迭代器值，将返回 const match_results<BidirectionalIterator>*。无法将内容存储到 regex_iterator 中。两个末尾迭代器始终相等。末尾迭代器不等于非末尾迭代器。当两个非末尾迭代器由相同参数构造时，它们相等。

```
namespace std {
  template <class BidirectionalIterator,
            class charT = typename iterator_traits<BidirectionalIterator>::value_type,
            class traits = regex_traits<charT>>
  class regex_iterator {
  public:
    using regex_type = basic_regex<charT, traits>;
    using iterator_category = forward_iterator_tag;
    using value_type = match_results<BidirectionalIterator>;
    using difference_type = ptrdiff_t;
    using pointer = const value_type*;
    using reference = const value_type&;

    regex_iterator();
    regex_iterator(BidirectionalIterator a, BidirectionalIterator b,
                   const regex_type& re,
                   regex_constants::match_flag_type m = regex_constants::match_default);
    regex_iterator(BidirectionalIterator, BidirectionalIterator,
                   const regex_type&&, match_flag_type = match_flag_type()) = delete;
    regex_iterator(const regex_iterator&);
    regex_iterator& operator=(const regex_iterator&);
    bool operator==(const regex_iterator&) const;
    bool operator!=(const regex_iterator&) const;
    const value_type& operator*() const;
    const value_type* operator->() const;
    regex_iterator& operator++();
    regex_iterator operator++(int);

  private:
    BidirectionalIterator begin; // exposition only
    BidirectionalIterator end; // exposition only
    const regex_type* pregex; // exposition only
    regex_constants::match_flag_type flags; // exposition only
    match_results<BidirectionalIterator> match; // exposition only
  };
}
```

2 类型为 `regex_iterator` 且不是末尾迭代器的对象，如果 `match[0].matched == true` 且 `match[0].first == match[0].second`，则持有一个零长度匹配。[注：例如，当匹配的正则表达式部分仅由断言（如 `^`、`$`、`\b`、`\B`）组成时，可能会发生这种情况。—— 结束注]

### 31.12.1.1 regex_iterator 构造函数 [re.regiter.cnstr]

regex_iterator();

1 效果：构造一个末尾迭代器。

regex_iterator(BidirectionalIterator a, BidirectionalIterator b,
 const regex_type& re,
 regex_constants::match_flag_type m = regex_constants::match_default);

2 效果：将 begin 和 end 分别初始化为 a 和 b，将 pregex 设置为 &re，将 flags 设置为 m，然后调用 regex_search(begin, end, match, *pregex, flags)。如果此调用返回 false，构造函数将 *this 设置为末尾迭代器。

### 31.12.1.2 regex_iterator 比较 [re.regiter.comp]

bool operator==(const regex_iterator& right) const;

1 返回：如果 *this 和 right 都是末尾迭代器，或者以下所有条件均成立，则返回 true：

- (1.1) — begin == right.begin，
- (1.2) — end == right.end，
- (1.3) — pregex == right.pregex，
- (1.4) — flags == right.flags，且
- (1.5) — match[0] == right.match[0]；
- 否则返回 false。

bool operator!=(const regex_iterator& right) const;

2 返回：!(*this == right)。

### 31.12.1.3 regex_iterator 间接访问 [re.regiter.deref]

const value_type& operator*() const;

1 返回：match。

const value_type* operator->() const;

2 返回：&match。

### 31.12.1.4 regex_iterator 递增 [re.regiter.incr]

regex_iterator& operator++();

1 效果：构造一个类型为 BidirectionalIterator 的局部变量 start，并用 match[0].second 的值对其进行初始化。

2 如果迭代器持有一个零长度匹配且 start == end，则该运算符将 *this 设置为末尾迭代器并返回 *this。

3 否则，如果迭代器持有一个零长度匹配，则该运算符调用：
 regex_search(start, end, match, *pregex,
 flags | regex_constants::match_not_null | regex_constants::match_continuous)

如果调用返回 true，则该运算符返回 *this。否则，该运算符递增 start，并继续执行，仿佛最近的匹配不是零长度匹配。

4 如果最近的匹配不是零长度匹配，则该运算符将 flags 设置为 flags | regex_constants::match_prev_avail 并调用 regex_search(start, end, match, *pregex, flags)。如果调用返回 false，则该运算符将 *this 设置为末尾迭代器。随后迭代器返回 *this。

5 在 regex_search 调用返回 true 的所有情况下，match.prefix().first 应等于 match[0].second 的先前值，并且对于半开区间 [0, match.size()) 中 match[i].matched 为 true 的每个索引 i，match.position(i) 应返回 distance(begin, match[i].first)。

6 [注：这意味着 match.position(i) 给出相对于目标序列开头的偏移量，这通常与传递给 regex_search 调用的序列的偏移量不同。—— 结束注]

7 实现如何进行这些调整未指定。

8 [注：这意味着编译器可能会调用特定于实现的搜索函数，在这种情况下，用户定义的 regex_search 特化不会被调用。—— 结束注]

regex_iterator operator++(int);

9 效果：仿佛通过：
```
regex_iterator tmp = *this;
++(*this);
return tmp;
```

### 31.12.2 类模板 regex_token_iterator [re.tokiter]

1 类模板 regex_token_iterator 是一个迭代器适配器；也就是说，它通过枚举序列中所有正则表达式出现的位置，并为每个找到的匹配提供一个或多个子表达式，为现有迭代器序列提供一种新的视图。迭代器枚举的每个位置都是 sub_match 类模板的一个实例，表示正则表达式中特定子表达式所匹配的内容。

2 当类 regex_token_iterator 用于枚举索引为 -1 的单个子表达式时，迭代器执行字段拆分：也就是说，它为字符容器序列中不匹配指定正则表达式的每个部分枚举一个子表达式。

3 构造后，迭代器查找并存储一个 regex_iterator<BidirectionalIterator> 类型的值 position，并将内部计数 N 设置为零。它还维护一个包含将被枚举的子表达式列表的序列 subs。每次使用 operator++ 时，计数 N 递增；如果 N 等于 subs.size()，则迭代器递增成员 position 并将计数 N 设置为零。

4 如果到达序列末尾（position 等于末尾迭代器），则迭代器变为等于末尾迭代器值，除非正在枚举的子表达式具有索引 -1，在这种情况下，迭代器枚举最后一个子表达式，该子表达式包含从最后一个正则表达式匹配结束到正在枚举的输入序列结束的所有字符，前提是这不会是一个空子表达式。

5 默认构造函数构造一个末尾迭代器对象，这是唯一可用作结束条件的合法迭代器。在末尾迭代器上使用 operator* 的结果未定义。对于任何其他迭代器值，将返回 const sub_match<BidirectionalIterator>&。在末尾迭代器上使用 operator-> 的结果未定义。对于任何其他迭代器值，将返回 const sub_match<BidirectionalIterator>*。

