Returns c.

+   (7.2) — Returns c.
+   If c != EOF, if the input sequence has a putback position available, and if strmode & constant is zero, assigns c to *--gnext.
+   Returns c.

+   (7.3) — If c == EOF and if the input sequence has a putback position available, assigns gnext - 1 to gnext.
+   Returns a value other than EOF.

+   8 Returns EOF to indicate failure.

+   9 Remarks: If the function can succeed in more than one of these ways, it is unspecified which way is chosen. The function can alter the number of putback positions available as a result of any call.

```
int_type underflow() override;
```

+   10 Effects: Reads a character from the input sequence, if possible, without moving the stream position past it, as follows:

+   (10.1) — If the input sequence has a read position available, the function signals success by returning (unsigned char)*gnext.

+   (10.2) — Otherwise, if the current write next pointer pnext is not a null pointer and is greater than the current read end pointer gend, makes a read position available by assigning to gend a value greater than gnext and no greater than pnext.
+   Returns (unsigned char)*gnext.

+   11 Returns EOF to indicate failure.

+   12 Remarks: The function can alter the number of read positions available as a result of any call.

```
pos_type seekoff(off_type off, seekdir way, openmode which = in | out) override;
```

+   13 Effects: Alters the stream position within one of the controlled sequences, if possible, as indicated in Table 146.

Table 146 — seekoff positioning

| Conditions | Result |
|---|---|
| (which & ios::in) != 0 | positions the input sequence |
| (which & ios::out) == 0 | positions the output sequence |
| (which & ios::in | ios::out) == (ios::in | ios::out) and way == either ios::beg or ios::end | positions both the input and the output sequences |
| Otherwise | the positioning operation fails. |

+   14 For a sequence to be positioned, if its next pointer is a null pointer, the positioning operation fails. Otherwise, the function determines newoff as indicated in Table 147.

+   15 If (newoff + off) < (seeklow - xbeg) or (seekhigh - xbeg) < (newoff + off), the positioning operation fails. Otherwise, the function assigns xbeg + newoff + off to the next pointer xnext.

+   16 Returns: pos_type(newoff), constructed from the resultant offset newoff (of type off_type), that