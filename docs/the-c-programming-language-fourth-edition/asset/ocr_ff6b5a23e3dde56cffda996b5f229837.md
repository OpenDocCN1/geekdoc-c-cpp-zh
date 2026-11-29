```
// return ~b[i]

operator bool() const noexcept;

// for x = b[i];

reference& flip() noexcept;

// b[i].flip();

};

// ...

};
```

For historical reasons, **bitset** differs in style from other standard-library classes. For example, if an index (also known as a _bit position_) is out of range, an **out_of_range** exception is thrown. No iterators are provided. Bit positions are numbered from right to left in the same way bits often are in a word, so the value of b[i] is **pow(2,i)**. Thus, a bitset can be thought of as an N-bit binary number: position:

+   9
+   8
+   7
+   6
+   5
+   4
+   3
+   2