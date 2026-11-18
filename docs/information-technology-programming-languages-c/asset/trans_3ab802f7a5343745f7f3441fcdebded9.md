

### 表 144 — strstreambuf(charT*, streamsize, charT*) 的影响

| 元素 | 值 |
| :--- | :--- |
| strmode | 0 |
| alsize | 未指定的值 |
| palloc | 空指针 |
| pfree | 空指针 |

- gnext_arg 应指向数组对象的第一个元素，该数组对象的元素数量 N 确定如下：
  - (4.1) — 如果 n > 0，N 为 n。
  - (4.2) — 如果 n == 0，N 为 std::strlen(gnext_arg)。
  - (4.3) — 如果 n < 0，N 为 INT_MAX。[331]
- 如果 pbeg_arg 是空指针，函数执行：
  - setg(gnext_arg, gnext_arg, gnext_arg + n);
- 否则，函数执行：
  - setg(gnext_arg, gnext_arg, pbeg_arg);
  - setp(pbeg_arg, pbeg_arg + n);

`strstreambuf(const char* gnext_arg, streamsize n);`
`strstreambuf(signed char* gnext_arg, streamsize n);`
`strstreambuf(unsigned char* gnext_arg, streamsize n);`

影响：与 strstreambuf((char*)gnext_arg,n) 的行为相同，但构造函数还会在 strmode 中设置 constant。

`virtual ~strstreambuf();`

影响：销毁 strstreambuf 类的对象。仅当 (strmode & allocated) != 0 且 (strmode & frozen) == 0 时，函数才会释放动态分配的数组对象。（D.6.1.3 描述了如何释放动态分配的数组对象。）

## D.6.1.2 成员函数 [depr.strstreambuf.members]

```
void freeze(bool freeze = true);
```

- 影响：如果 strmode & dynamic 非零，则按以下方式更改动态数组对象的冻结状态：
  - (1.1) — 如果 freeze 为 true，函数在 strmode 中设置 frozen。
  - (1.2) — 否则，它会清除 strmode 中的 frozen。

```
char* str();
```

影响：调用 freeze()，然后返回输入序列的起始指针 gbeg。
备注：返回值可以是空指针。

```
int pcount() const;
```

331) 函数签名 strlen(const char*) 在 <cstring> (24.5.3) 中声明。宏 INT_MAX 在 <climits> (21.3.5) 中定义。

## D.6.1.3 streambuf 被覆盖的虚函数 [depr.strstreambuf.virtuals]

```
int_type overflow(int_type c = EOF) override;
```

影响：如果可能，以以下两种方式之一将 c 指定的字符追加到输出序列：
- 如果 c == EOF，并且输出序列有可用的写入位置或函数使可用写入位置（如下所述），则将 c 赋值给 *pnext++。
  返回 (unsigned char)c。
- 如果 c == EOF，则没有字符可追加。
  返回非 EOF 的值。

返回 EOF 表示失败。

备注：该函数可能因任何调用而更改可用的写入位置数量。

要使可用写入位置，函数会重新分配（或最初分配）一个带有足够元素数量 n 的数组对象，以容纳当前数组对象（如果有），加上至少一个额外的写入位置。否则，未指定可用的额外写入位置数量。332) 如果 palloc 不是空指针，函数调用 (*palloc)(n) 来分配新的动态数组对象。否则，它会计算表达式 new charT[n]。在两种情况下，如果分配失败，函数返回 EOF。否则，它会在 strmode 中设置 allocated。

要释放先前存在的动态数组对象，其首元素地址为 p：如果 pfree 不是空指针，函数调用 (*pfree)(p)。否则，它会计算表达式 delete[] p。

如果 (strmode & dynamic) == 0，或者 (strmode & frozen) != 0，函数无法扩展数组（以更长的长度重新分配它）来使可用写入位置。

```
int_type pbackfail(int_type c = EOF) override;
```

将 c 指定的字符回退到输入序列，如果可能，以下列三种方式之一：
- 如果 c == EOF，输入序列有可用的回退位置，且 (char)c == gnext[-1]，则将 gnext - 1 赋值给 gnext。
  返回 c。
- 如果 c == EOF，输入序列有可用的回退位置，且 strmode & constant 为零，则将 c 赋值给 *--gnext。
  返回 c。
- 如果 c == EOF 且输入序列有可用的回退位置，则将 gnext - 1 赋值给 gnext。

返回非 EOF 的值。

返回 EOF 表示失败。

备注：如果函数可以以多种方式之一成功，则未指定选择哪种方式。该函数可能因任何调用而更改可用的回退位置数量。

```
int_type underflow() override;
```

332) 实现应在做出此决定时考虑 alsize。

影响：如果可能，从 *输入序列* 读取一个字符，而不将流位置移过它，如下所示：

- 如果输入序列有可用的读取位置，函数通过返回 (*unsigned char)*gnext 来表示成功。

- 否则，如果当前写入下一个指针 *next* 不是空指针且大于当前读取结束指针 *gend*，则通过向 *gend* 赋值大于 *gnext* 且不大于 *next* 的值来使可用读取位置。返回 (*unsigned char)*gnext。

返回 EOF 表示失败。

备注：该函数可能因任何调用而更改可用的读取位置数量。

```
pos_type seekoff(off_type off, seekdir way, ios_base::openmode which = in | out) override;
```

影响：如果可能，按表 145 所示更改受控序列之一中的流位置。

| 条件 | 结果 |
|---|---|
| (which & ios::in) != 0 | 定位输入序列 |
| (which & ios::out) != 0 | 定位输出序列 |
| (which & ios::in | ios::out) == (ios::in | ios::out) 且 way 为 ios::beg 或 ios::end | 同时定位输入序列和输出序列 |
| 否则 | 定位操作失败。 |

要定位序列，如果其下一个指针是空指针，定位操作失败。否则，函数按表 146 所示确定 *newoff*。

| 条件 | newoff 值 |
|---|---|
| way == ios::beg | 0 |
| way == ios::cur | 下一个指针减去起始指针（*xnext - xbeg*）。 |
| way == ios::end | seekhigh 减去起始指针（seekhigh - xbeg）。 |

如果 (newoff + off) < (seeklow - xbeg) 或 (seekhigh - xbeg) < (newoff + off)，定位操作失败。否则，函数将 xbeg + newoff + off 赋值给下一个指针 *xnext*。

返回：pos_type(newoff)，由结果偏移量 *newoff*（类型为 *off_type*）构造，如果可能，存储结果流位置。如果定位操作失败，或构造的对象无法表示结果流位置，则返回值为 pos_type(off_type(-1))。

```
pos_type seekpos(pos_type sp, ios_base::openmode which = ios_base::in | ios_base::out) override;
```

影响：如果可能，将受控序列之一中的流位置更改为与 sp 中存储的流位置对应（如下所述）。
- 如果 (which & ios::in) != 0，定位输入序列。
- 如果 (which & ios::out) != 0，定位输出序列。
- 如果函数未定位任何序列，定位操作失败。

要定位序列，如果其下一个指针是空指针，定位操作失败。否则，函数从 sp.offset() 确定 newoff：
- 如果 newoff 是无效的流位置，具有负值，或具有大于 (seekhigh - seeklow) 的值，定位操作失败。
- 否则，函数将 newoff 加到起始指针 xbeg，并将结果存储在下一个指针 xnext 中。

返回：pos_type(newoff)，由结果偏移量 newoff（类型为 off_type）构造，如果可能，存储结果流位置。如果定位操作失败，或构造的对象无法表示结果流位置，则返回值为 pos_type(off_type(-1))。

```
streambuf<char>* setbuf(char* s, streamsize n) override;
```

影响：由实现定义，但 setbuf(0, 0) 没有效果。

## D.6.2 类 istream [depr.istream]

```
namespace std {
class istream : public basic_istream<char> {
public:
explicit istream(const char* s);
explicit istream(char* s);
istream(const char* s, streamsize n);
istream(char* s, streamsize n);
virtual ~istream();

streambuf* rdbuf() const;
char* str() const;
private:
strstreambuf sb; // exposition only
};
```

类 istream 支持读取 strstreambuf 类的对象。它提供一个 strstreambuf 对象来控制关联的数组对象。为便于说明，此处呈现的维护数据如下：
- (1.1) — sb，strstreambuf 对象。

## D.6.2.1 istream 构造函数 [depr.istream.cons]

```
explicit istream(const char* s);
explicit istream(char* s);
```

影响：构造 istream 类的对象，使用 istream(&sb) 初始化基类，并使用 strstreambuf(s,0) 初始化 sb。s 应指定 NTBS 的第一个元素。

```
istream(const char* s, streamsize n);
istream(char* s, streamsize n);
```

