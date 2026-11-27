

# Table 107 — fmtflags 效果

| Element | Effect(s) if set |
|---|---|
| boolalpha | 以字母格式插入和提取 bool 类型 |
| dec | 以十进制基数转换整数输入或生成整数输出 |
| fixed | 生成定点表示法的浮点输出 |
| hex | 以十六进制基数转换整数输入或生成整数输出 |
| internal | 在某些生成输出的指定内部位置添加填充字符，如果未指定此类位置，则与 right 相同 |
| left | 在某些生成输出的右侧（最终位置）添加填充字符 |
| oct | 以八进制基数转换整数输入或生成整数输出 |
| right | 在某些生成输出的左侧（初始位置）添加填充字符 |
| scientific | 生成科学计数法的浮点输出 |
| showbase | 生成前缀，指示生成的整数输出的数值基数 |
| showpoint | 在生成的浮点输出中无条件生成小数点字符 |
| showpos | 在非负生成的数值输出中生成 + 号 |
| skipws | 在某些输入操作前跳过前导空白 |
| unitbuf | 在每次输出操作后刷新输出 |
| uppercase | 在生成输出中将某些小写字母替换为其大写等效字母 |

# Table 108 — fmtflags 常量

| Constant | Allowable values |
|---|---|
| adjustfield | left | right | internal |
| basefield | dec | oct | hex |
| floatfield | scientific | fixed |

# Table 109 — iostate 效果

| Element | Effect(s) if set |
|---|---|
| badbit | 指示输入或输出序列的完整性丢失（例如来自文件的不可恢复读取错误）； |
| eofbit | 指示输入操作到达了输入序列的末尾； |
| failbit | 指示输入操作未能读取预期字符，或输出操作未能生成所需字符。 |

# Table 110 — openmode 效果

| Element | Effect(s) if set |
|---|---|
| app | 每次写入前定位到末尾 |
| ate | 打开后立即定位到末尾 |
| binary | 以二进制模式（而非文本模式）执行输入和输出 |
| in | 以输入方式打开 |
| out | 以输出方式打开 |
| trunc | 打开时截断现有流 |

The type `seekdir` is an enumerated type (17.4.2.1.3) that contains the elements indicated in Table 111.
类型 `seekdir` 是一个枚举类型（17.4.2.1.3），包含表 111 中指示的元素。

# Table 111 — seekdir 效果

| Element | Meaning |
|---|---|
| beg | 请求相对于流开头的定位（用于后续输入或输出） |
| cur | 请求相对于序列中当前位置的定位 |
| end | 请求相对于序列当前末尾的定位 |

## 27.5.3.1.6 类 ios_base::Init [ios::Init]

```
namespace std {
class ios_base::Init {
public:
    Init();
    ~Init();
private:
    static int init_cnt; // exposition only
};
}
```

类 Init 描述了一个对象，其构造确保构造在 <iostream>（27.4）中声明的八个对象，这些对象将文件流缓冲区与由 <cstdio>（27.11.1）中声明的函数提供的标准 C 流相关联。

出于说明目的，此处呈现的维护数据如下：

- static int init_cnt，计算类 Init 的构造函数和析构函数调用次数，初始化为零。

```
Init();
```

效果：构造类 Init 的对象。如果 cin、cout、cerr、clog、wcin、wcout、wcerr 和 wclog 对象尚未构造和初始化，则构造并初始化它们。

```
~Init();
```

效果：销毁类 Init 的对象。如果该类不再存在其他实例，则调用 cout.flush()、cerr.flush()、clog.flush()、wcout.flush()、wcerr.flush()、wclog.flush()。

## 27.5.3.2 ios_base 状态函数 [fmtflags.state]

```
fmtflags flags() const;
```

返回：输入和输出的格式控制信息。

```
fmtflags flags(fmtflags fmtfl);
```

后置条件：fmtfl == flags()。

返回：flags() 的先前值。

```
fmtflags setf(fmtflags fmtfl);
```

效果：在 flags() 中设置 fmtfl。

返回：flags() 的先前值。

```
fmtflags setf(fmtflags fmtfl, fmtflags mask);
```

效果：在 flags() 中清除 mask，在 flags() 中设置 fmtfl & mask。
返回：flags() 的先前值。

void unsetf(fmtflags mask);
效果：在 flags() 中清除 mask。

streamsize precision() const;
返回：某些输出转换生成的精度。

streamsize precision(streamsize prec);
后置条件：prec == precision()。
返回：precision() 的先前值。

streamsize width() const;
返回：某些输出转换生成的最小字段宽度（字符数）。

streamsize width(streamsize wide);
后置条件：wide == width()。
返回：width() 的先前值。

## 27.5.3.3 ios_base 函数 [ios.base.locales]

locale imbue(const locale& loc);
效果：调用每个已注册的回调对 (fn, index)（27.5.3.6），作为 (*fn)(imbue_event, *this, index)，时机使得在 fn 内部调用 ios_base::getloc() 返回新的区域设置值 loc。
返回：getloc() 的先前值。
后置条件：loc == getloc()。

locale getloc() const;
返回：如果未设置区域设置，则返回构造时生效的全局 C++ 区域设置 locale() 的副本。否则，返回已设置的区域设置，用于执行依赖区域设置的输入和输出操作。

## 27.5.3.4 ios_base 静态成员 [ios.members.static]

bool sync_with_stdio(bool sync = true);
返回：如果标准 iostream 对象（27.4）的先前状态已同步，则返回 true，否则返回 false。首次调用时，该函数返回 true。
效果：如果在调用之前已使用标准流执行过任何输入或输出操作，则效果由实现定义。否则，以 false 参数调用时，它允许标准流独立于标准 C 流运行。
当标准 iostream 对象 str 与标准 stdio 流 f 同步时，通过 fputc(f, c) 插入字符 c 的效果与 str.rdbuf()->sputc(c) 的效果相同，适用于任何字符序列；通过

```
c = fgetc(f);
is the same as the effect of
c = str.rdbuf()->bumpc();
for any sequences of characters; and the effect of pushing back a character c by
ungetc(c, f);
is the same as the effect of
str.rdbuf()->sputbackc(c);
for any sequence of characters.²⁹²
```

## 27.5.3.5 ios_base 存储函数 [ios.base.storage]

```
static int xalloc();
```

1 返回：index ++。

2 备注：多个线程对该函数的并发访问不应导致数据竞争（1.10）。

```
long& iword(int idx);
```

3 效果：如果 iarray 为空指针，则分配大小未指定的 long 数组，并将指向其首元素的指针存储在 iarray 中。然后该函数根据需要扩展 iarray 所指向的数组，以包含元素 iarray[idx]。数组中每个新分配的元素初始化为零。对该对象的任何其他操作后，返回的引用将失效。²⁹³ 但是，所引用存储的值会被保留，因此在下一次调用 copyfmt 之前，使用相同索引调用 iword 会得到对同一值的另一个引用。如果函数失败²⁹⁴ 且 *this 是 basic_ios<> 对象或子对象的基类子对象，则效果等同于在派生对象上调用 basic_ios<>::setstate(badbit)（可能会抛出失败）。

4 返回：成功时返回 iarray[idx]。失败时，返回一个初始化为 0 的有效 long&。

```
void*& pword(int idx);
```

5 效果：如果 parray 为空指针，则分配大小未指定的 void 指针数组，并将指向其首元素的指针存储在 parray 中。然后该函数根据需要扩展 parray 所指向的数组，以包含元素 parray[idx]。数组中每个新分配的元素初始化为空指针。对该对象的任何其他操作后，返回的引用将失效。但是，所引用存储的值会被保留，因此在下一次调用 copyfmt 之前，使用相同索引调用 pword 会得到对同一值的另一个引用。如果函数失败²⁹⁵ 且 *this 是 basic_ios<> 对象或子对象的基类子对象，则效果等同于在派生对象上调用 basic_ios<>::setstate(badbit)（可能会抛出失败）。

6 返回：成功时返回 parray[idx]。失败时，返回一个初始化为 0 的有效 void*&。

7 备注：对同一对象随后调用 pword(int) 后，先前的返回值可能不再有效。

## 27.5.3.6 ios_base 回调 [ios.base.callback]

```
void register_callback(event_callback fn, int index);
```

292) 这意味着可以将对标准 iostream 对象的操作与对相应 stdio 流的操作任意混合。从实际角度看，同步通常意味着标准 iostream 对象和标准 stdio 对象共享缓冲区。

293) 实现可以自由地将 iarray 指向的整数数组和 parray 指向的指针数组实现为稀疏数据结构，可能为每个数组带有一个一元素缓存。

294) 例如，因为它无法分配空间。

295) 例如，因为它无法分配空间。

