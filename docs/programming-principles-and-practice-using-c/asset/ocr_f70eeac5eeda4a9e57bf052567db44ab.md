We can draw bit patterns like this and it is good to get a feel for bit patterns, but it soon becomes tedious. Here is a little program that converts integers to their bit representation:

```
int main()
{
    int i;
    while (cin>>i)
        cout << dec << i << " == "
        << hex << "0x" << i << " =="
        << bitset<8*sizeof(int)>(i) << '\n';
}
```

To print the individual bits of the integer, we use a standard library bitset:

```
bitset<8*sizeof(int)>(i)
```

A bitset is a fixed number of bits. In this case, we use the number of bits in an int – 8*sizeof(int) – and initialize that bitset with our integer i.

![](bbox=[0.082, 0.49, 0.146, 0.547])

# TRY THIS

> Get the bits example to work and try out a few values to develop a feel for binary and hexadecimal representations. If you get confused about the representation of negative values, just try again after reading §25.5.3.

# 25.5.2 bitset

The standard library template class bitset from <bitset> is used to represent and manipulate sets of bits. Each bitset is of a fixed size, specified at construction:

```
bitset<4> flags;
bitset<128> dword_bits;
bitset<12345> lots;
```

A bitset is by default initialized to “all zeros” but is typically given an initializer; bitset initializers can be unsigned integers or strings of zeros and ones. For example:

```
bitset<4> flags = 0xb;
bitset<128> dword_bits(string("1010101010101010"));
```