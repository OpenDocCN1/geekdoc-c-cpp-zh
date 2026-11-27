
动态分配的数组对象被释放。)

### D.5.1.2 成员函数

```
void freeze(bool freezefl = true);
```

影响：如果 strmode & dynamic 非零，则按如下方式更改动态数组对象的冻结状态：

- (1.1) — 如果 freezefl 为 true，则函数在 strmode 中设置 frozen。
- (1.2) — 否则，它在 strmode 中清除 frozen。

```
char* str();
```

影响：调用 freeze()，然后返回输入序列的起始指针 gbeg。

备注：返回值可以是空指针。

```
int pcount() const;
```

影响：如果输出序列的下一个指针 pnext 是空指针，则返回零。否则，返回数组对象的当前有效长度，即下一个指针减去输出序列的起始指针，pnext — pbeg。

### D.5.1.3 strstreambuf 重写的虚函数

```
int_type overflow(int_type c = EOF) override;
```

影响：如果可能，以以下两种方式之一将 c 指定的字符追加到输出序列：

- (1.1) — 如果 c != EOF，并且输出序列有可用的写入位置或函数使一个写入位置可用（如下文所述），则将 c 赋给 *pnext++。
- (1.2) — 如果 c == EOF，则没有字符可追加。

返回 EOF 以指示失败。

备注：作为任何调用的结果，函数可以更改可用的写入位置数量。

要使一个写入位置可用，函数会重新分配（或最初分配）一个具有足够元素数 n 的数组对象，以容纳当前数组对象（如果有），外加至少一个额外的写入位置。否则，未指定可用的额外写入位置数量。332) 如果 palloc 不是空指针，则函数调用 (*palloc)(n) 来分配新的动态数组对象。否则，它求值表达式 new char[n]。在任一情况下，如果分配失败，则函数返回 EOF。否则，它在 strmode 中设置 allocated。

要释放一个先前存在的动态数组对象，其首元素地址为 p：如果 pfree 不是空指针，则函数调用 (*pfree)(p)。否则，它求值表达式 delete[]p。

如果 (strmode & dynamic) == 0，或 (strmode & frozen) != 0，则函数不能扩展数组（以更长的长度重新分配它）来使一个写入位置可用。

```
int_type pbackfail(int_type c = EOF) override;
```

如果可能，以以下三种方式之一将 c 指定的字符放回输入序列：

- (7.1) — 如果 c != EOF，输入序列有可用的回退位置，且 (char)c == gnext[-1]，则将 gnext - 1 赋给 gnext。
  返回 c。
- (7.2) — 如果 c != EOF，输入序列有可用的回退位置，且 strmode & constant 为零，则将 c 赋给 *--gnext。
  返回 c。
- (7.3) — 如果 c == EOF 且输入序列有可用的回退位置，则将 gnext - 1 赋给 gnext。
  返回一个非 EOF 的值。

返回 EOF 以指示失败。

备注：如果函数可以通过多种方式之一成功，则未指定选择哪种方式。作为任何调用的结果，函数可以更改可用的回退位置数量。

```
int_type underflow() override;
```

影响：如果可能，从输入序列读取一个字符，而不将流位置移过它，如下所示：

- (10.1) — 如果输入序列有可用的读取位置，则函数通过返回 (unsigned char)*gnext 来表示成功。
- (10.2) — 否则，如果当前写入下一个指针 pnext 不是空指针且大于当前读取结束指针 gend，则通过将 gend 赋为大于 gnext 且不大于 pnext 的值来使一个读取位置可用。
  返回 (unsigned char)*gnext。

返回 EOF 以指示失败。

备注：作为任何调用的结果，函数可以更改可用的读取位置数量。

```
pos_type seekoff(off_type off, seekdir way, openmode which = in | out) override;
```

影响：如果可能，按表 146 所示更改受控序列之一中的流位置。

表 146 — seekoff 定位

| 条件 | 结果 |
|---|---|
| (which & ios::in) != 0 | 定位输入序列 |
| (which & ios::out) == 0 | 定位输出序列 |
| (which & ios::in | ios::out) == (ios::in | ios::out) 且 way 为 ios::beg 或 ios::end | 同时定位输入序列和输出序列 |
| 否则 | 定位操作失败。 |

对于要定位的序列，如果其下一个指针是空指针，则定位操作失败。否则，函数按表 147 所示确定 newoff。

如果 (newoff + off) < (seeklow - xbeg) 或 (seekhigh - xbeg) < (newoff + off)，则定位操作失败。否则，函数将 xbeg + newoff + off 赋给下一个指针 xnext。

返回：pos_type(newoff)，由结果偏移量 newoff（off_type 类型）构造，该偏移量

| 条件 | newoff 值 |
| :--- | :--- |
| way == ios::beg | 0 |
| way == ios::cur | 下一个指针减去起始指针（xnext - xbeg）。 |
| way == ios::end | seekhigh 减去起始指针（seekhigh - xbeg）。 |

如果可能，存储结果流位置。如果定位操作失败，或构造的对象无法表示结果流位置，则返回值为 pos_type(off_type(-1))。

```
pos_type seekpos(pos_type sp, ios_base::openmode which = ios_base::in | ios_base::out) override;
```

影响：如果可能，按以下描述更改受控序列之一中的流位置，使其对应于 sp 中存储的流位置。

- 如果 (which & ios::in) != 0，则定位输入序列。
- 如果 (which & ios::out) != 0，则定位输出序列。
- 如果函数未定位任何序列，则定位操作失败。

对于要定位的序列，如果其下一个指针是空指针，则定位操作失败。否则，函数从 sp.offset() 确定 newoff：

- 如果 newoff 是无效的流位置、具有负值或具有大于 (seekhigh - seeklow) 的值，则定位操作失败。
- 否则，函数将 newoff 加到起始指针 xbeg 并将结果存储在下一个指针 xnext 中。

返回：pos_type(newoff)，由结果偏移量 newoff（off_type 类型）构造，该偏移量如果可能，存储结果流位置。如果定位操作失败，或构造的对象无法表示结果流位置，则返回值为 pos_type(off_type(-1))。

```
streambuf<char>* setbuf(char* s, streamsize n) override;
```

影响：由实现定义，但 setbuf(0, 0) 没有效果。

## D.5.2 类 istrstream [depr.istrstream]

```
namespace std {
class istrstream : public basic_istream<char> {
public:
explicit istrstream(const char* s);
explicit istrstream(char* s);
istrstream(const char* s, streamsize n);
istrstream(char* s, streamsize n);
virtual ~istrstream();

strstreambuf* rdbuf() const;
char* str();
private:
strstreambuf sb; // exposition only
};
}
```

类 istrstream 支持读取类 strstreambuf 的对象。它提供一个 strstreambuf 对象来控制关联的数组对象。出于说明目的，此处呈现的维护数据如下：

- sb，strstreambuf 对象。

### D.5.2.1 istrstream 构造函数 [depr.istrstream.cons]

```
explicit istrstream(char* s);
explicit istrstream(char* s);
```

影响：构造一个类 istrstream 的对象，使用 istream(&sb) 初始化基类，并使用 strstreambuf(s,0) 初始化 sb。s 应指定 NTBS 的第一个元素。

```
istrstream(const char* s, streamsize n);
istrstream(char* s, streamsize n);
```

影响：构造一个类 istrstream 的对象，使用 istream(&sb) 初始化基类，并使用 strstreambuf(s,n) 初始化 sb。s 应指定长度为 n 个元素的数组的第一个元素，且 n 应大于零。

### D.5.2.2 成员函数 [depr.istrstream.members]

```
strstreambuf* rdbuf() const;
```

返回：const_cast<strstreambuf*>(&sb)。

```
char* str();
```

返回：rdbuf()->str()。

## D.5.3 类 ostrstream [depr.ostrstream]

```
namespace std {
class ostrstream : public basic_ostream<char> {
public:
ostrstream();
ostrstream(char* s, int n, ios_base::openmode mode = ios_base::out);
virtual ~ostrstream();

strstreambuf* rdbuf() const;
void freeze(bool freezefl = true);
char* str();
int pcount() const;
private:
strstreambuf sb; // exposition only
};
}
```

类 ostrstream 支持写入类 strstreambuf 的对象。它提供一个 strstreambuf 对象来控制关联的数组对象。出于说明目的，此处呈现的维护数据如下：

- sb，strstreambuf 对象。

### D.5.3.1 ostrstream 构造函数 [depr.ostrstream.cons]

```
ostrstream();
```

影响：构造一个类 ostrstream 的对象，使用 ostream(&sb) 初始化基类，并使用 strstreambuf() 初始化 sb。

