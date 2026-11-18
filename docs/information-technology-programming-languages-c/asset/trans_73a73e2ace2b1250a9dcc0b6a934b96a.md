

| 值 | 含义 |
|---|---|
| ok | 已完成转换 |
| partial | 并非所有源字符都已转换 |
| error | 在 [from, from_end) 中遇到了无法转换的字符 |
| noconv | internT 和 externT 是相同类型，且输入序列与转换后的序列相同 |

如果返回值为 partial 且 (from_next == from_end)，则表示目标序列尚未吸收所有可用的目标元素，或者在生成另一个目标元素之前还需要更多源元素。

```
result do_unshift(state& state, externT* to, externT* to_end, externT& to_next) const;
```

- 6. 要求：(to <= to_end) 定义明确且为真；state 已初始化，如果在序列开头，否则等于转换序列中前面字符的结果。
- 7. 效果：从 to 开始放置应追加以终止序列的字符，当当前 state& 由 state 给出。237 存储不超过 (to_end - to) 个目标元素，并使 to_next 指针指向最后成功存储的元素之后。
- 8. 返回：枚举值，如表 72 所总结。

| 值 | 含义 |
|---|---|
| ok | 已完成序列 |
| partial | 鉴于 state 的值，终止序列所需的空间超过 to_end - to 个目标元素 |
| error | 发生了未指定的错误 |
| noconv | 此 state_type 不需要终止 |

```
int do_encoding() const noexcept;
```

- 9. 返回：如果 externT 序列的编码依赖于状态，则为 -1；否则为生成一个内部字符所需的 externT 字符的常数个数；如果该数不是常数，则为 0。238

```
bool do_always_noconv() const noexcept;
```

- 10. 返回：如果 do_in() 和 do_out() 对所有有效参数值都返回 noconv，则为 true。codecvt<char, char, mbstate_t> 返回 true。

```
int do_length(state& state, const externT* from, const externT* from_end, size_t max) const;
```

- 11. 要求：(from <= from_end) 定义明确且为真；state 已初始化，如果在序列开头，否则等于转换序列中前面字符的结果。

237) 通常这些将生成字符以将状态返回到 state()。
238) 如果 encoding() 返回 -1，则在生成单个 internT 字符时可能会消耗超过 max_length() 个 externT 元素，并且在产生最终 internT 字符的那些元素之后，序列末尾可能会出现额外的 externT 元素。

效果：对 state 参数的影响“就好像”它调用了 do_in(state, from, from_end, from, to, to_max, to) 来指向至少包含 max 个元素的缓冲区。

返回：(from_next-from)，其中 from_next 是范围 [from, from_end] 中的最大值，使得范围 [from, from_next) 中的值序列表示 max 或更少个类型为 internT 的有效完整字符。特化版本 codecvt<char, char, mbstate_t> 返回 max 和 (from_end-from) 中的较小值。

```
int do_max_length() const noexcept;
```

返回：对于任何有效范围 [from, from_end) 和 stateT 值 state，do_length(state, from, from_end, 1) 可以返回的最大值。特化版本 codecvt<char, char, mbstate_t>::do_max_length() 返回 1。

## 25.4.1.5 类模板 codecvt_byname

```
namespace std {
template <class internT, class externT, class stateT>
class codecvt_byname : public codecvt<internT, externT, stateT> {
public:
explicit codecvt_byname(const char*, size_t refs = 0);
explicit codecvt_byname(const string&, size_t refs = 0);
protected:
~codecvt_byname();
};
}
```

## 25.4.2 数值类别

类 num_get<> 和 num_put<> 处理数值格式化和解析。为多种数值类型提供了虚函数。实现可以（但不需要）将较小类型的提取委托给较大类型的提取器：239)

25.4.2 子章节中 num_put 和 num_get 成员函数的所有规范仅适用于表 69 和表 70（25.3.1.1.1）要求的特化版本，即 num_get<char>、num_get<wchar_t>、num_get<C, InputIterator>、num_put<char>、num_put<wchar_t> 和 num_put<C, OutputIterator>。这些特化版本引用 ios_base& 参数用于格式规范（25.4），引用其关联的区域设置用于 numpunct<> facet 以识别所有数值标点偏好，并引用 ctype<> facet 以执行字符分类。

标准 iostream 的提取器和插入器成员使用 num_get<> 和 num_put<> 成员函数来格式化和解析数值（30.7.4.2.1, 30.7.5.2.1）。

## 25.4.2.1 类模板 num_get

```
namespace std {
template <class charT, class InputIterator = istreambuf_iterator<charT>>
class num_get : public locale::facet {
public:
using char_type = charT;
using iter_type = InputIterator;
explicit num_get(size_t refs = 0);
iter_type get(iter_type in, iter_type end, ios_base&,
ios_base::iostate& err, bool& v) const;
iter_type get(iter_type in, iter_type end, ios_base&,
ios_base::iostate& err, long& v) const;
iter_type get(iter_type in, iter_type end, ios_base&,
ios_base::iostate& err, long long& v) const;
iter_type get(iter_type in, iter_type end, ios_base&,
ios_base::iostate& err, unsigned short& v) const;
iter_type get(iter_type in, iter_type end, ios_base&,
ios_base::iostate& err, unsigned int& v) const;
iter_type get(iter_type in, iter_type end, ios_base&,
ios_base::iostate& err, unsigned long& v) const;
iter_type get(iter_type in, iter_type end, ios_base&,
ios_base::iostate& err, unsigned long long& v) const;
iter_type get(iter_type in, iter_type end, ios_base&,
ios_base::iostate& err, float& v) const;
iter_type get(iter_type in, iter_type end, ios_base&,
ios_base::iostate& err, double& v) const;
iter_type get(iter_type in, iter_type end, ios_base&,
ios_base::iostate& err, long double& v) const;

static locale::id id;

protected:
num_get();
virtual iter_type do_get(iter_type, iter_type, ios_base&,
ios_base::iostate& err, bool& v) const;
virtual iter_type do_get(iter_type, iter_type, ios_base&,
ios_base::iostate& err, long& v) const;
virtual iter_type do_get(iter_type, iter_type, ios_base&,
ios_base::iostate& err, long long& v) const;
virtual iter_type do_get(iter_type, iter_type, ios_base&,
ios_base::iostate& err, unsigned short& v) const;
virtual iter_type do_get(iter_type, iter_type, ios_base&,
ios_base::iostate& err, unsigned int& v) const;
virtual iter_type do_get(iter_type, iter_type, ios_base&,
ios_base::iostate& err, unsigned long& v) const;
virtual iter_type do_get(iter_type, iter_type, ios_base&,
ios_base::iostate& err, unsigned long long& v) const;
virtual iter_type do_get(iter_type, iter_type, ios_base&,
ios_base::iostate& err, float& v) const;
virtual iter_type do_get(iter_type, iter_type, ios_base&,
ios_base::iostate& err, double& v) const;
virtual iter_type do_get(iter_type, iter_type, ios_base&,
ios_base::iostate& err, long double& v) const;
virtual iter_type do_get(iter_type, iter_type, ios_base&,
ios_base::iostate& err, void*& v) const;
};
}
```

1 facet num_get 用于从输入序列（例如 istream）中解析数值。

## 25.4.2.1.1 num_get 成员

```
iter_type get(iter_type in, iter_type end, ios_base& str,
 ios_base::iostate& err, bool& val) const;
 iter_type get(iter_type in, iter_type end, ios_base& str,
 ios_base::iostate& err, long& val) const;
 iter_type get(iter_type in, iter_type end, ios_base& str,
 ios_base::iostate& err, long long& val) const;
 iter_type get(iter_type in, iter_type end, ios_base& str,
 ios_base::iostate& err, unsigned short& val) const;
 iter_type get(iter_type in, iter_type end, ios_base& str,
 ios_base::iostate& err, unsigned int& val) const;
 iter_type get(iter_type in, iter_type end, ios_base& str,
 ios_base::iostate& err, unsigned long& val) const;
 iter_type get(iter_type in, iter_type end, ios_base& str,
 ios_base::iostate& err, unsigned long long& val) const;
 iter_type get(iter_type in, iter_type end, ios_base& str,
 ios_base::iostate& err, float& val) const;
 iter_type get(iter_type in, iter_type end, ios_base& str,
 ios_base::iostate& err, double& val) const;
 iter_type get(iter_type in, iter_type end, ios_base& str,
 ios_base::iostate& err, long double& val) const;
 iter_type get(iter_type in, iter_type end, ios_base& str,
 ios_base::iostate& err, void*& val) const;
```

1 返回：do_get(in, end, str, err, val)。

## 25.4.2.1.2 num_get 虚函数

```
iter_type do_get(iter_type in, iter_type end, ios_base& str,
 ios_base::iostate& err, long& val) const;
 iter_type do_get(iter_type in, iter_type end, ios_base& str,
 ios_base::iostate& err, long long& val) const;
 iter_type do_get(iter_type in, iter_type end, ios_base& str,
 ios_base::iostate& err, unsigned short& val) const;
 iter_type do_get(iter_type in, iter_type end, ios_base& str,
 ios_base::iostate& err, unsigned int& val) const;
 iter_type do_get(iter_type in, iter_type end, ios_base& str,
 ios_base::iostate& err, unsigned long& val) const;
 iter_type do_get(iter_type in, iter_type end, ios_base& str,
 ios_base::iostate& err, unsigned long long& val) const;
 iter_type do_get(iter_type in, iter_type end, ios_base& str,
 ios_base::iostate& err, float& val) const;
 iter_type do_get(iter_type in, iter_type end, ios_base& str,
 ios_base::iostate& err, double& val) const;
 iter_type do_get(iter_type in, iter_type end, ios_base& str,
 ios_base::iostate& err, long double& val) const;
 iter_type do_get(iter_type in, iter_type end, ios_base& str,
 ios_base::iostate& err, void*& val) const;
```

1 效果：从 in 读取字符，根据 str.flags()、use_facet<ctype<charT>>(charT)(loc) 和 use_facet<numpunct<charT>>(charT)(loc) 对其进行解释，其中 loc 是 str.getloc()。

2 此操作的详细过程分为三个阶段：

- (2.1) — 阶段 1：确定转换说明符
- (2.2) — 阶段 2：从 in 提取字符并确定格式的对应 char 值

