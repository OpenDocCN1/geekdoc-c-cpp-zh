```
// oops!
}
```

ptg10564057

Many such problems can be alleviated by providing container versions of the standard-library algorithms. For example:

```
template<typename Cont>
void sort(Cont& c)
{
static_assert(Range<Cont>(), "sort(): Cont argument not a Range");
static_assert(Sortable<Iterator<Cont>>(), "sort(): Cont argument not Sortable"); std::sort(begin(c),end(c));
}
```

```
template<typename Cont1, typename Cont2>
void copy(const Cont1& source , Cont2& target)
{
static_assert(Range<Cont1>(), "copy(): Cont1 argument not a Range"); static_assert(Range<Cont2>(), "copy(): Cont2 argument not a Range");
```

# Section 32.2.1

# Sequences

```
if (target.siz e()<source .size()) throw out_of_range e{"copy target too small"}; std::copy(source .begin(),source .end(),target.begin());
```