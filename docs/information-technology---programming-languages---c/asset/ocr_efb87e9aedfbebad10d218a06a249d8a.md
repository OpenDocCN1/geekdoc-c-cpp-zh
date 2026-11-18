```
static constexpr result_type max() { return Engine::max(); }

// constructors and seeding functions
discard_block_engine();
explicit discard_block_engine(const Engine& e);
explicit discard_block_engine(Engine&& e);
explicit discard_block_engine(result_type s);
template<class Sseq> explicit discard_block_engine(Sseq& q);
void seed();
void seed(result_type s);
template<class Sseq> void seed(Sseq& q);

// generating functions
result_type operator()();
void discard(unsigned long long z);

// property functions
const Engine& base() const noexcept { return e; };

private:
Engine e; // exposition only
int n; // exposition only
};
```

4 The following relations shall hold: 0 < r and r <= p.

5 The textual representation consists of the textual representation of e followed by the value of n.

6 In addition to its behavior pursuant to section 26.5.1.5, each constructor that is not a copy constructor sets n to 0.

# ## 26.5.4.3 Class template independent_bits_engine [rand.adapt.ibits]

1 An independent_bits_engine random number engine adaptor combines random numbers that are produced by some base engine e, so as to produce random numbers with a specified number of bits w. The state x_i of an independent_bits_engine engine adaptor object x consists of the state e_i of its base engine e; the size of the state is the size of e's state.

2 The transition and generation algorithms are described in terms of the following integral constants:

+   a) Let R = e.max() - e.min() + 1 and m = floor(log R).

+   b) With n as determined below, let w0 = floor(w/n), n0 = n - w mod n, y0 = 2^n0 floor(R/2^n0), and y1 = 2^(n0+1) floor(R/2^(n0+1)).

+   c) Let n = floor(w/m) if and only if the relation R - y0 <= floor(y0/n) holds as a result. Otherwise let n = 1 + floor(w/m).

[Note: The relation w = n0*w0 + (n - n0)*(w0 + 1) always holds. — end note]

3 The transition algorithm is carried out by invoking e() as often as needed to obtain n0 values less than y0 + e.min() and n - n0 values less than y1 + e.min().

4 The generation algorithm uses the values produced while advancing the state as described above to yield a quantity S obtained as if by the following algorithm:

```
S = 0;
for (k = 0; k != n0; k += 1) {
```

§ 26.5.4.3