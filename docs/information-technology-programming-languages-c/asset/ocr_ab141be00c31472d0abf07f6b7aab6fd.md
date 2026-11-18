```
char_type fill() const;
```

Returns: The character used to pad (fill) an output conversion to the specified field width.

```
char_type fill(char_type fillch);
```

Postconditions: traits::eq(fillch, fill()).

Returns: The previous value of fill().

```
basic_ios& copyfmt(const basic_ios& rhs);
```

Effects: If (this == &rhs) does nothing. Otherwise assigns to the member objects of *this the corresponding member objects of rhs as follows:

+   1. calls each registered callback pair (fn, index) as (*fn)(erase_event, *this, index);
+   2. assigns to the member objects of *this the corresponding member objects of rhs, except that
+      - rdstate(), rdbuf(), and exceptions() are left unchanged;
+      - the contents of arrays pointed at by pword and iword are copied, not the pointers themselves,296 and
+      - if any newly stored pointer values in *this point at objects stored outside the object rhs and those objects are destroyed when rhs is destroyed, the newly stored pointer values are altered to point at newly constructed copies of the objects;
+   3. calls each callback pair that was copied from rhs as (*fn)(copyfmt_event, *this, index);
+   4. calls exceptions(rhs.exceptions()).

> [Note: The second pass through the callback pairs permits a copied pword value to be zeroed, or to have its referent deep copied or reference counted, or to have other special action taken. — end note]

Postconditions: The postconditions of this function are indicated in Table 114.

Table 114 — basic_ios::copyfmt() effects

| Element | Value |
|---|---|
| rdbuf() | unchanged |
| tie() | rhs.tie() |
| rdstate() | unchanged |
| exceptions() | rhs.exceptions() |
| flags() | rhs.flags() |
| width() | rhs.width() |
| precision() | rhs.precision() |
| fill() | rhs.fill() |
| getloc() | rhs.getloc() |

Returns: *this.

```
void move(basic_ios& rhs);
void move(basic_ios& rhs);
```

Postconditions: *this shall have the state that rhs had before the function call, except that rdbuf() shall return 0. rhs shall be in a valid but unspecified state, except that rhs.rdbuf() shall return the same value as it returned before the function call, and rhs.tie() shall return 0.

296) This suggests an infinite amount of copying, but the implementation can keep track of the maximum element of the arrays that is nonzero.