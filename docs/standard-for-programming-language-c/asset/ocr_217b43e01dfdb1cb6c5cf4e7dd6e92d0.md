```
result in(
    stateT& state,
    const externT* from, const externT* from_end, const externT*& from_next,
    internT* to, internT* to_end, internT*& to_next) const;
    Returns: do_in(state, from, from_end, from_next, to, to_end, to_next).

int encoding() const noexcept;
    Returns: do_encoding().

bool always_noconv() const noexcept;
    Returns: do_always_noconv().

int length(stateT& state, const externT* from, const externT* from_end, size_t max) const;
    Returns: do_length(state, from, from_end, max).

int max_length() const noexcept;
    Returns: do_max_length().
```

# 22.4.1.4.2 codecvt virtual functions

```
result do_out(
    stateT& state,
    const internT* from, const internT* from_end, const internT*& from_next,
    externT* to, externT* to_end, externT*& to_next) const;

result do_in(
    stateT& state,
    const externT* from, const externT* from_end, const externT*& from_next,
    internT* to, internT* to_end, internT*& to_next) const;
```

+   1 Requires: (from <= from_end && <= to_end) well-defined and true; state initialized, if at the beginning of a sequence, or else equal to the result of converting the preceding characters in the sequence.

+   2 Effects: Translates characters in the source range [from, from_end), placing the results in sequential positions starting at destination to. Converts no more than (from_end – from) source elements, and stores no more than (to_end – to) destination elements. Stops if it encounters a character it cannot convert. It always leaves the from_next and to_next pointers pointing one beyond the last element successfully converted. If returns noconv, internT and externT are the same type and the converted sequence is identical to the input sequence [from, from_next). to_next is set equal to to, the value of state is unchanged, and there are no changes to the values in [to, to_end).

+   3 A codecvt facet that is used by basic_filebuf (27.9) shall have the property that if do_out(state, from, from_end, from_next, to, to_end, to_next) would return ok, where from != from_end, then do_out(state, from, from + 1, from_end, to, to_end, to_next) shall also return ok, and that if do_in(state, from, from_end, from_next, to, to_end, to_next) would return ok, where to != to_end, then do_in(state, from, from_end, from_next, to, to + 1, to_next)