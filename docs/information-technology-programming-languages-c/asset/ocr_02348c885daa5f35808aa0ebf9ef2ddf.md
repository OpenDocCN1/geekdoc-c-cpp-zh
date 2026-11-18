# 25.4.2.2.2 num_put virtual functions

```
iter_type do_put(iter_type out, ios_base& str, char_type fill, long val) const;
iter_type do_put(iter_type out, ios_base& str, char_type fill, long long val) const;
iter_type do_put(iter_type out, ios_base& str, char_type fill, unsigned long val) const;
iter_type do_put(iter_type out, ios_base& str, char_type fill, unsigned long long val) const;
iter_type do_put(iter_type out, ios_base& str, char_type fill, signed long long val) const;
iter_type do_put(iter_type out, ios_base& str, char_type fill, double val) const;
iter_type do_put(iter_type out, ios_base& str, char_type fill, long double val) const;
iter_type do_put(iter_type out, ios_base& str, char_type fill, const void* val) const;
```

Effects: Writes characters to the sequence out, formatting val as desired. In the following description, a local variable initialized with:

```
locale loc = str.getloc();
```

The details of this operation occur in several stages:

+   - Stage 1: Determine a print conversion specifier spec and determine the characters that would be printed by printf (30.11) given this conversion specifier for printf(spec, val)
+   - assuming that the current locale is the "C" locale.
+   - Stage 2: Adjust the representation by converting each char determined by stage 1 to a charT using a conversion and values returned by members of use_facet<numpunct<charT>>(str.getloc())
+   - Stage 3: Determine where padding is required.
+   - Stage 4: Insert the sequence into the out.

Detailed descriptions of each stage follow.

Returns: out.

# Stage 1: The first action of stage 1 is to determine a conversion specifier. The tables that describe this determination use the following local variables

```
fmtflags flags = str.flags();
fmtflags basefield = (flags & (ios_base::basefield));
fmtflags uppercase = (flags & (ios_base::uppercase));
fmtflags floatfield = (flags & (ios_base::floatfield));
fmtflags showpos = (flags & (ios_base::showpos));
fmtflags showbase = (flags & (ios_base::showbase));
fmtflags showpoint = (flags & (ios_base::showpoint));
```

All tables used in describing stage 1 are ordered. That is, the first line whose condition is true applies. A line without a condition is the default behavior when none of the earlier lines apply.

For conversion from an integral type other than a character type, the function determines the integral conversion specifier as indicated in Table 75.

# Table 75 — Integer conversions

| State | stdio equivalent |
|---|---|
| basefield == ios_base::oct | %o |
| (basefield == ios_base::hex) && uppercase | %X |
| basefield == ios_base::hex | %x |
| for a signed integral type | %d |
| for an unsigned integral type | %u |