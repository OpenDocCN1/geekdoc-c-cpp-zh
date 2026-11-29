```
void f()  // low-level, old-style line read
{
  char word[MAX_WORD][MAX_LINE];   // MAX_WORD arrays of MAX_LINE char each
  int i = 0;
  while(cin.getline(word[i++],MAX_LINE,'\n') && i<MAX_WORD)
    /* do nothing */;
}
```

For these functions, it is not immediately obvious what terminated the read:

+   * We found the terminator.
+   * We read the maximum number of characters.
+   * We hit end-of-file.
+   * There was a non-format input error.

The last two alternatives are handled by looking at the file state (§38.3). Typically, the appropriate actions are quite different for these cases.

A `read(p,n)` does not write a `0` to the array after the characters read. Obviously, the formatted input operators are simpler to use and less error-prone than the unformatted ones.

The following functions depend on the detailed interaction between the stream buffer (§38.6) and the real data source and should be used only if necessary and then very carefully:

**Unformatted Input (§iso.27.7.2.3)**

| `x=in.peek()` | `x` is the current input character; `x` is not extracted from `in`'s stream buffer and will be the next character read |
| `n=in.readsome(p,n)` | If `rdbuf()–in.avail()==–1`, call `setstate(eofbit)`; otherwise read at `min(n,most rdbuf()–in.avail())` characters into `p`...; `n` is the number of characters read |
| `x=in.sync()` | Synchronize buffers: `in.rdbuf()->pubsync()` |
| `pos=in.tellg()` | `pos` is the position of `in`'s get pointer |
| `in.seekg(pos)` | Place `in`'s get pointer at position `pos` |
| `in.seekg(off,dir)` | Place `in`'s get pointer at the offset `off` in the direction `dir` |

# ### 38.4.2 Output Operations

Output operations are provided by `ostream` (§38.6.1), found in `<ostream>` except for the ones writing out a `string`; those are found in `<ostrstream>`.

```
template<typname C, typname Tr=char_traits<C>>
class basic_ostream : virtual public basic_ios<C,Tr> {
public:
  using char_type = C;
  using int_type = typname Tr::int_type;
  using pos_type = typname Tr::pos_type;
  using off_type = typname Tr::off_type;
  using traits_type = Tr;
```