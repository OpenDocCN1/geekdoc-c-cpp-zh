
char toupper(char c) const;
const char* toupper(char* low, const char* high) const;
char tolower(char c) const;
const char* tolower(char* low, const char* high) const;

char widen(char c) const;
const char* widen(const char* low, const char* high, char* to) const;
char narrow(char c, char dfault) const;
const char* narrow(const char* low, const char* high,
             char dfault, char* to) const;

static locale::id id;
static const size_t table_size = implementation-defined;

const mask* table() const noexcept;
static const mask* classic_table() noexcept;

protected:
ctype();
virtual char do_toupper(char c) const;
virtual const char* do_toupper(char* low, const char* high) const;
virtual char do_tolower(char c) const;
virtual const char* do_tolower(char* low, const char* high) const;

virtual char do_widen(char c) const;
virtual const char* do_widen(const char* low,
                 const char* high,
                 char* to) const;
virtual char do_narrow(char c, char dfault) const;
virtual const char* do_narrow(const char* low,
                     const char* high,
                     char dfault, char* to) const;

};
};

1 提供了 ctype<char> 的特化，以便对类型 char 的成员函数可以内联实现。24) 成员 table_size 的实现定义值至少为 256。

## 22.4.1.3.1 ctype<char> 析构函数

~ctype();

1 效果：如果构造函数的第一个参数非零，且其第二个参数为 true，则执行 delete [] table()。

## 22.4.1.3.2 ctype<char> 成员

1 在以下成员描述中，对于 v >= table_size 的 unsigned char 值 v，假设 table()[v] 具有实现特定的值（对于每个这样的值 v 可能不同），而不执行数组查找。

explicit ctype(const mask* tbl = 0, bool del = false,
         size_t refs = 0);

211) 仅提供 char（而非 unsigned char 和 signed char）形式。该特化在标准中指定，而非作为实现细节，因为它影响 ctype<char> 的派生接口。

要求：tbl 为 0 或至少包含 table_size 个元素的数组。

效果：将其 refs 参数传递给其基类构造函数。

bool is(mask m, char c) const;
const char* is(mask* low, const char* high,
             mask* vec) const;

效果：第二种形式，对于范围 [low,high) 中的所有 *p，将 table()[(unsigned char)*p] 的值赋给 vec[p-low]。

返回：第一种形式返回 table()[(unsigned char)c] & m；第二种形式返回 high。

const char* scan_is(mask m,
             const char* low, const char* high) const;

返回：范围 [low,high) 中最小的 p，使得 table()[(unsigned char)*p] & m 为 true。

const char* scan_not(mask m,
             const char* low, const char* high) const;

返回：范围 [low,high) 中最小的 p，使得 table()[(unsigned char)*p] & m 为 false。

char toupper(char c) const;
const char* toupper(char* low, const char* high) const;

返回：分别返回 do_toupper(c) 或 do_toupper(low, high)。

char tolower(char c) const;
const char* tolower(char* low, const char* high) const;

返回：分别返回 do_tolower(c) 或 do_tolower(low, high)。

char widen(char c) const;
const char* widen(const char* low, const char* high,
                  char* to) const;

返回：分别返回 do_widen(c) 或 do_widen(low, high, to)。

char narrow(char c, char dfault) const;
const char* narrow(const char* low, const char* high,
                   char dfault, char* to) const;

返回：分别返回 do_narrow(c, dfault) 或 do_narrow(low, high, dfault, to)。

const mask* table() const noexcept;

返回：第一个构造函数参数，如果它非零，否则 classic_table()。

## 22.4.1.3.3 ctype<char> 静态成员

static const mask* classic_table() noexcept;

返回：指向大小为 table_size 的数组的首元素的指针，该数组表示 "C" 区域设置中的字符分类。

## 22.4.1.3.4 ctype<char> 虚函数 [facet.ctype.char.virtuals]

char do_toupper(char) const;
const char* do_toupper(char* low, const char* high) const;
char do_tolower(char) const;
const char* do_tolower(char* low, const char* high) const;

virtual char do_widen(char c) const;
virtual const char* do_widen(const char* low,
                             const char* high,
                             char* to) const;

virtual char do_narrow(char c, char dfault) const;
virtual const char* do_narrow(const char* low,
                                const char* high,
                                char dfault, char* to) const;

这些函数的描述与 ctype 类模板中同名成员（22.4.1.1.1）相同。

## 22.4.1.4 类模板 codecvt [locale.codecvt]

namespace std {
  class codecvt_base {
    public:
      enum result { ok, partial, error, noconv };
  };

  template <class internT, class externT, class stateT>
  class codecvt : public locale::facet, public codecvt_base {
    public:
      typedef internT intern_type;
      typedef externT extern_type;
      typedef stateT state_type;

      explicit codecvt(size_t refs = 0);

      result out(stateT& state,
                 const internT* from, const internT* from_end, const internT*& from_next,
                 externT* to, externT* to_end, externT*& to_next) const;

      result unshift(stateT& state,
                     externT* to, externT* to_end, externT*& to_next) const;

      result in(stateT& state,
                const externT* from, const externT* from_end, const externT*& from_next,
                internT* to, internT* to_end, internT*& to_next) const;

      int encoding() const noexcept;
      bool always_noconv() const noexcept;
      int length(stateT&, const externT* from, const externT* end,
                 size_t max) const;
      int max_length() const noexcept;

      static locale::id id;

    protected:
      ~codecvt();
      virtual result do_out(stateT& state,
                            const internT* from, const internT* from_end, const internT*& from_next,
                            externT* to, externT* to_end, externT*& to_next) const;
      virtual result do_in(stateT& state,
                           const externT* from, const externT* from_end, const externT*& from_next,
                           internT* to, internT* to_end, internT*& to_next) const;
      virtual result do_unshift(stateT& state,
                                externT* to_end, externT*& to_next) const;
      virtual int do_encoding() const noexcept;
      virtual bool do_always_noconv() const noexcept;
      virtual int do_length(stateT&, const externT* from,
                            const externT* end, size_t max) const;
      virtual int do_max_length() const noexcept;
  };
}

- 1 类 codecvt<internT, externT, stateT> 用于在一种字符编码与另一种字符编码之间进行转换，例如从宽字符到多字节字符，或在宽字符编码（如 Unicode 和 EBCDIC）之间转换。

- 2 stateT 参数选择正在映射之间的字符编码对。

- 3 表 81（22.3.1.1.1）中要求的特化转换实现定义的本机字符集。codecvt<char, char, mbstate_t> 实现退化转换；它根本不进行转换。特化 codecvt<char16_t, char, mbstate_t> 在 UTF-16 和 UTF-8 编码方案之间转换，特化 codecvt<char32_t, char, mbstate_t> 在 UTF-32 和 UTF-8 编码方案之间转换。codecvt<wchar_t, char, mbstate_t> 在窄字符和宽字符的本机字符集之间转换。mbstate_t 上的特化在库实现者已知的编码之间执行转换。可以通过对用户定义的 stateT 类型进行特化来转换其他编码。stateT 对象可以包含与专用 do_in 或 do_out 成员通信时有用的任何状态。

## 22.4.1.4.1 codecvt 成员 [locale.codecvt.members]

result out(stateT& state,
           const internT* from, const internT* from_end, const internT*& from_next,
           externT* to, externT* to_end, externT*& to_next) const;

1 返回：do_out(state, from, from_end, from_next, to, to_end, to_next)

result unshift(stateT& state,
               externT* to, externT* to_end, externT*& to_next) const;

2 返回：do_unshift(state, to, to_end, to_next)

result in(stateT& state,
          const externT* from, const externT* from_end, const externT*& from_next,
          internT* to, internT* to_end, internT*& to_next) const;

3 返回：do_in(state, from, from_end, from_next, to, to_end, to_next)

int encoding() const noexcept;

4 返回：do_encoding()
