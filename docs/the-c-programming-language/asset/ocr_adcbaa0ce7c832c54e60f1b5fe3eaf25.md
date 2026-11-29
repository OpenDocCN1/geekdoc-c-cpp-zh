```
using Col = collate<char>;
const Col& global (use_facet<Col>(locale()));  // from the current global locale
int i0 (global.compare(s1b,s1e,s2b,s2e));

const Col& my_col (use_facet<Col>(locale("")));  // from my preferred locale
int i1 (my_col.compare(s1b,s1e,s2b,s2e));

const Col& n_col (use_facet<Col>(locale(name)));  // from a named locale
int i2 (n_col.compare(s1b,s1e,s2b,s2e));
```

Notationally, it can be more convenient to use `collate`'s `compare()` indirectly through a `locale`'s `operator()` (§39.2.2). For example:

```
void f(const string& s1, const string& s2, const string& name)
{
    int i0 = locale()($1,s2);             // compare using the current global locale
    int i1 = locale("")($1,s2);           // compare using my preferred locale
    int i2 = locale(name)($1,s2);         // compare using the named locale
    // ...
}
```

It is not difficult to imagine cases in which `i0`, `i1`, and `i2` differ. Consider this sequence of words from a German dictionary:

```
Dialekt, Diät, dich, Dicht, Dichtung
```

According to convention, nouns (only) are capitalized, but the ordering is not case sensitive.

A case-sensitive German sort would place all words starting with **D** before **d**:

```
Dialekt, Diät, Dichtung, dich, Dicht, dichten
```

The **a** (umlaut **a**) is treated as “a kind of **a**”, so it comes before **e**. However, in most common character sets, the numeric value of **a** is larger than the numeric value of **c**. Consequently, `int('c')<int('a')`, and the simple default sort based on numeric values gives:

```
Dialekt, Dichtung, Diät, dich, dichten
```

Writing a compare function that orders this sequence correctly according to the dictionary is an interesting exercise.

# 39.4.1.1  Named `collate`

A `collate_byname` is a version of `collate` for a `locale` named by a constructor string argument:

```
template<class C>
class collate_byname : public collate<C> {  // note: no id and no new functions
public:
    typedef basic_string<C> string_type;

    explicit collate_byname(const char*, size_t r = 0);  // construct from named locale
    explicit collate_byname(const string&, size_t r = 0);
```