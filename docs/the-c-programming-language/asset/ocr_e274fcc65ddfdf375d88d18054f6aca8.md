The `state_type` argument `st` indicates the state of the input character sequence at the start of the call of `in()`. This is significant when the external character representation uses shift states. Note that `st` is a (non-`const`) reference argument: at the end of the call, `st` holds the shift state of the input sequence. This allows a programmer to deal with `partial` conversions and to convert a long sequence using several calls to `in()`.

A call `out(st,b,e,next,b2,e2,next2)` converts `[b:e)` from the internal to the external representation in the same way the `in()` converts from the external to the internal representation.

A character stream must start and end in a “neutral” (unshifted) state. Typically, that state is `state_type()`.

A call `unshift(ss,b,e,next)` looks at `st` and places characters in `[b:e)` as needed to bring a sequence of characters back to that unshifted state. The result of `unshift()` and the use of `next` are done just like `out()`.

A call `length(st,b,e,max)` returns the number of characters that `in()` could convert from `[b:e)`. Return values from `encoding()` mean:

+   - -1  The encoding of the external character set uses state (for example, uses shift and unshift character sequences).
+   - 0  The encoding uses varying number of bytes to represent individual characters (for example, a character representation might use a bit in a byte to indicate whether 1 or 2 bytes are used to represent that character).
+   - n  Every character of the external character representation is n bytes.

A call `always_nocvrt()` returns `true` if no conversion is required between the internal and the external character sets and `false` otherwise. Clearly, `always_nocvrt()==true` opens the possibility for the implementation to provide the maximally efficient implementation that simply doesn’t invoke the conversion functions.

A call `cvt_max_length()` returns the maximum value that `cvt.length(ss,p,q,n)` can return for a valid set of arguments.

The simplest code conversion that I can think of is one that converts input to uppercase. Thus, this is about as simple as a `codecvt` can be and still perform a service:

```
class Cvt_to_upper : public codecvt<char,char,mbstate_t> {
   // convert to uppercase
   public:
      explicit Cvt_to_upper(size_t r = 0) : codecvt(r) { }

   protected:
      // read external representation, write internal representation:
      result do_in(State& s,
               const char* from, const char* from_end, const char*& from_next,
               char* to, char* to_end, char*& to_next
               ) const override;

      // read internal representation, write external representation:
      result do_out(State& s,
               const char* from, const char* from_end, const char*& from_next,
               char* to, char* to_end, char*& to_next
               ) const override;
```