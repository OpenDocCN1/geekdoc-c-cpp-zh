```
long v) const;
virtual iter_type do_put(iter_type, ios_base&, char_type fill,
long long v) const;
virtual iter_type do_put(iter_type, ios_base&, char_type fill,
unsigned long) const;
virtual iter_type do_put(iter_type, ios_base&, char_type fill,
unsigned long long) const;
virtual iter_type do_put(iter_type, ios_base&, char_type fill,
double v) const;
virtual iter_type do_put(iter_type, ios_base&, char_type fill,
long double v) const;
virtual iter_type do_put(iter_type, ios_base&, char_type fill,
);
};
}
```

1 The facet num_put is used to format numeric values to a character sequence such as an ostream.

# 22.4.2.2.1 num_put members [facet.num.put.members]

+   1 iter_type put(iter_type out, ios_base& str, char_type fill,
+   bool val) const;
+   iter_type put(iter_type out, ios_base& str, char_type fill,
+   long val) const;
+   iter_type put(iter_type out, ios_base& str, char_type fill,
+   long long val) const;
+   iter_type put(iter_type out, ios_base& str, char_type fill,
+   unsigned long) const;
+   iter_type put(iter_type out, ios_base& str, char_type fill,
+   unsigned long long) const;
+   iter_type put(iter_type out, ios_base& str, char_type fill,
+   double val) const;
+   iter_type put(iter_type out, ios_base& str, char_type fill,
+   long double val) const;
+   iter_type put(iter_type out, ios_base& str, char_type fill,
+   const void* val) const;

1 Returns: do_put(out, str, fill, val).

# 22.4.2.2.2 num_put virtual functions [facet.num.put.virtuals]

+   iter_type do_put(iter_type out, ios_base& str, char_type fill,
+   long val) const;
+   iter_type do_put(iter_type out, ios_base& str, char_type fill,
+   long long val) const;
+   iter_type do_put(iter_type out, ios_base& str, char_type fill,
+   unsigned long) const;
+   iter_type do_put(iter_type out, ios_base& str, char_type fill,
+   unsigned long long) const;
+   iter_type do_put(iter_type out, ios_base& str, char_type fill,
+   double val) const;
+   iter_type do_put(iter_type out, ios_base& str, char_type fill,
+   long double val) const;
+   iter_type do_put(iter_type out, ios_base& str, char_type fill,
+   const void* val) const;