+   (1.2) — The controlled output sequence can be not writable.

+   (1.3) — The controlled sequences can be associated with the contents of other representations for character sequences, such as external files.

+   (1.4) — The controlled sequences can support operations directly to or from associated sequences.

+   (1.5) — The controlled sequences can impose limitations on how the program can read characters from a sequence, write characters to a sequence, put characters back into an input sequence, or alter the stream position.

2 Each sequence is characterized by three pointers which, if non-null, all point into the same charT array object. The array object represents, at any moment, a (sub)sequence of characters from the sequence. Operations performed on a sequence alter the values stored in these pointers, perform reads and writes directly to or from associated sequences, and alter “the stream position” and conversion state as needed to maintain this subsequence relationship. The three pointers are:

+   (2.1) — the beginning pointer, or lowest element address in the array (called xbeg here);

+   (2.2) — the next pointer, or next element address that is a current candidate for reading or writing (called xnext here);

+   (2.3) — the end pointer, or first element address beyond the end of the array (called xend here).

3 The following semantic constraints shall always apply for any set of three pointers for a sequence, using the pointer names given immediately above:

+   (3.1) — If xnext is not a null pointer, then xbeg and xend shall also be non-null pointers into the same charT array, as described above; otherwise, xbeg and xend shall also be null.

+   (3.2) — If xnext is not a null pointer and xnext < xend for an output sequence, then a write position is available. In this case, *xnext shall be assignable as the next element to write (to put, or to store a character value, into the sequence).

+   (3.3) — If xnext is not a null pointer and xbeg < xnext for an input sequence, then a putback position is available. In this case, xnext[-1] shall have a defined value and is the next (preceding) element to store a character that is put back into the input sequence.

+   (3.4) — If xnext is not a null pointer and xnext < xend for an input sequence, then a read position is available. In this case, *xnext shall have a defined value and is the next element to read (to get, or to obtain a character value, from the sequence).

# 30.6.3 Class template basic_streambuf [streambuf]

```
namespace std {
template <class charT, class traits = char_traits<charT>>
class basic_streambuf {
public:
    using char_type = charT;
    using int_type = typename traits::int_type;
    using pos_type = typename traits::pos_type;
    using off_type = typename traits::off_type;
    using traits_type = traits;

    virtual ~basic_streambuf();

    // 30.6.3.2.1, locales
    locale pubimbue(const locale& loc);
    locale getloc() const;
```