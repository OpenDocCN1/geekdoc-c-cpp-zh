
```
template<class Seq> explicit linear_congruential_engine(Sseq& q);
```

6 Effects: Constructs a linear_congruential_engine object. With k = \(\lfloor \log_2 m \rfloor\) and a an array (or equivalent) of length k + 3, invokes q.generate(a + 0, a + k + 3) and then computes \(S = \left( \sum_{j=0}^{k-1} a_{j+3} \cdot 2^{32j} \right) \bmod m\). If S is 0, sets the engine's state to 1, else sets the engine's state to S.

### 29.6.3.2 Class template mersenne_twister_engine

1 A mersenne_twister_engine random number engine produces unsigned integer numbers in the closed interval [0, 2^w - 1]. The state x_i of a mersenne_twister_engine object x is of size n and consists of a sequence X of n values of the type delivered by x; all subsequences applied to X are to be taken modulo n.

2 The transition algorithm employs a twisted generalized feedback shift register defined by shift values n and m, a twist value r, and a conditional xor-mask a. To improve the uniformity of the result, the bits of the raw shift register are additionally tempered (i.e., scrambled) according to a bit-scrambling matrix defined by values u, d, s, b, t, c, and l.

The state transition is performed as follows:

- a) Concatenate the upper w - r bits of X_{i-1-n} with the lower r bits of X_{i+1-n} to obtain an unsigned integer value Y.
- b) With \alpha = a : (Y bitand 1), set X_i to X_{i+m-n} xor (Y >> 1) xor \alpha.

The sequence X is initialized with the help of an initialization multiplier f.

3 The generation algorithm determines the unsigned integer values z1, z2, z3, z4 as follows, then delivers z4 as its result:

- a) Let z1 = X_i xor ((X_i >> u) bitand d).
- b) Let z2 = z1 xor ((z1 << s) bitand b).
- c) Let z3 = z2 xor ((z2 << t) bitand c).
- d) Let z4 = z3 xor (z3 >> l).

```cpp
template<class UIntType, size_t w, size_t n, size_t m, size_t r,
UIntType a, size_t u, UIntType d, size_t s,
UIntType b, size_t t, UIntType c,
size_t l>
class mersenne_twister_engine {
public:
// types
// result_type = UIntType;

// engine characteristics
static constexpr size_t word_size = w;
static constexpr size_t state_size = n;
static constexpr size_t shift_size = m;
static constexpr size_t mask_bits = r;
static constexpr UIntType xor_mask = a;
static constexpr size_t tempering_u = u;
static constexpr size_t tempering_d = d;
static constexpr size_t tempering_s = s;
static constexpr size_t tempering_b = b;
static constexpr size_t tempering_t = t;
static constexpr size_t tempering_c = c;
static constexpr size_t tempering_l = l;
static constexpr UIntType initialization_multiplier = f;
static constexpr result_type min() { return 0; }
static constexpr result_type max() { return 2^w - 1; }
static constexpr result_type default_seed = 5489u;

// constructors and seeding functions
explicit mersenne_twister_engine(result_type value = default_seed);
template<class Sseq> explicit mersenne_twister_engine(Sseq& q);
void seed(result_type value = default_seed);
template<class Sseq> void seed(Sseq& q);

// generating functions
result_type operator()();
void discard(unsigned long long z);
};
```

270) The name of this engine refers, in part, to a property of its period: For properly-selected values of the parameters, the period is closely related to a large Mersenne prime number.

- 4 The following relations shall hold: 0 < m, m < n, 2u < w, r <= w, u < w, s < w, t < w, 1 <= w, w <= numeric_limits<UIntType>::digits, a <= (1u<<w) - 1u, b <= (1u<<w) - 1u, c <= (1u<<w) - 1u, d <= (1u<<w) - 1u, and f <= (1u<<w) - 1u.

- 5 The textual representation of xi consists of the values of Xi-n,...,Xi-1, in that order.

- 6 Effects: Constructs a mersenne_twister_engine object. Sets X-n to value mod 2^w. Then, iteratively for i = 1-n,...,-1, sets Xi to [f * (Xi-1 xor (Xi-1 >> (w - 2))) + i mod n] mod 2^w .

- 7 Complexity: O(n).

- 8 Effects: Constructs a mersenne_twister_engine(Sseq& q); With k = [w/32] and a an array (or equivalent) of length n*k, invokes q.generate(a+0, a+n*k) and then, iteratively for i = -n,...,-1, sets Xi to (sum_{j=0}^{k-1} a_{k(i+n)+j} * 2^{32j}) mod 2^w. Finally, if the most significant w - r bits of X-n are zero, and if each of the other resulting Xi is 0, changes X-n to 2^{w-1}.

### 29.6.3.3 Class template subtract_with_carry_engine [rand.eng.sub]

- 1 A subtract_with_carry_engine random number engine produces unsigned integer numbers.

- 2 The state xi of a subtract_with_carry_engine object x is of size r, and consists of a sequence X of r integer values 0 <= Xi < m = 2^w; all subscripts applied to X are to be taken modulo r. The state xi additionally consists of an integer c (known as the carry) whose value is either 0 or 1.

- 3 The state transition is performed as follows:
- a) Let Y = Xi-s - Xi-r - c.
- b) Set Xi to Y mod m. Set c to 1 if Y < 0, otherwise set c to 0.
[Note: This algorithm corresponds to a modular linear function of the form TA(xi) = (a * xi) mod b, where b is of the form m^r - m^s + 1 and a = b - (b - 1)/m. --end note]

- 4 The generation algorithm is given by GA(xi) = y, where y is the value produced as a result of advancing the engine's state as described above.

```cpp
template<class UIntType, size_t w, size_t s, size_t r>
class subtract_with_carry_engine {
public:
// types
using result_type = UIntType;
// engine characteristics
static constexpr size_t word_size = w;
static constexpr size_t short_lag = s;
static constexpr size_t long_lag = r;
static constexpr result_type min() { return 0; }
static constexpr result_type max() { return m - 1; }
static constexpr result_type default_seed = 19780503u;
// constructors and seeding functions
explicit subtract_with_carry_engine(result_type value = default_seed);
template<class Sseq> explicit subtract_with_carry_engine(Sseq& q);
void seed(result_type value = default_seed);
template<class Sseq> void seed(Sseq& q);
// generating functions
result_type operator()();
void discard(unsigned long long z);
};
```

5 The following relations shall hold: 0u < s, s < r, 0 < w, and w <= numeric_limits<UIntType>::digits.

6 The textual representation consists of the values of X_{i-r}, ..., X_{i-1}, in that order, followed by c.

7 Effects: Constructs a subtract_with_carry_engine object. Sets the values of X_{-r}, ..., X_{-1}, in that order, as specified below. If X_{-1} is then 0, sets c to 1; otherwise sets c to 0.
To set the values X_k, first construct e, a linear_congruential_engine object, as if by the following definition:
linear_congruential_engine<result_type, 40014u,0u,2147483563u> e(value == 0u ? default_seed : value);
Then, to set each X_k, obtain new values z_0, ..., z_{n-1} from n = [w/32] successive invocations of e taken modulo 2^{32}. Set X_k to \sum_{j=0}^{n-1} z_j \cdot 2^{32j} \pmod m.

8 Complexity: Exactly n invocations of e.

9 Effects: Constructs a subtract_with_carry_engine(Sseq& q);

Effects: Constructs a subtract_with_carry_engine object. With k = [w/32] and a an array (or equivalent) of length r * k, invokes q.generate(a + 0, a + r * k) and then, iteratively for i = -r, ..., -1, sets X_i to (\sum_{j=0}^{k-1} a_{k(i+j)+j} \cdot 2^{32j}) \pmod m. If X_{-1} is then 0, sets c to 1; otherwise sets c to 0.

## 29.6.4 Random number engine adaptor class templates

### 29.6.4.1 In general

- 1 Each type instantiated from a class template specified in this section 29.6.4 satisfies the requirements of a random number engine adaptor (29.6.5) type.

- 2 Except where specified otherwise, the complexity of each function specified in this section 29.6.4 is constant.

- 3 Except where specified otherwise, no function described in this section 29.6.4 throws an exception.

4 Every function described in this section 29.6.4 that has a function parameter q of type Sseq& for a template type parameter named Sseq that is different from type seed_seq throws an exception if the invocation of q.generate throws.

5 Descriptions are provided in this section 29.6.4 only for adaptor operations that are not described in section 29.6.1.5 or for operations where there is additional semantic information. In particular, declarations for copy constructors, for copy assignment operators, for streaming operators, and for equality and inequality operators are not shown in the synopses.

6 Each template specified in this section 29.6.4 requires one or more relationships, involving the value(s) of its non-type template parameter(s), to hold. A program instantiating any of these templates is ill-formed if any such required relationship fails to hold.

### 29.6.4.2 Class template discard_block_engine

- 1 A discard_block_engine random number engine adaptor produces random numbers selected from those produced by some base engine e. The state xi of a discard_block_engine engine adaptor object x consists of the state ei of its base engine e and an additional integer n. The size of the state is the size of e's state plus 1.

- 2 The transition algorithm discards all but r > 0 values from each block of p >= r values delivered by e. The state transition is performed as follows: If n >= r, advance the state of e from ei to ei+p-r and set n to 0. In any case, then increment n and advance e's current state ej to ej+1.

- 3 The generation algorithm yields the value returned by the last invocation of e() while advancing e's state as described above.

```cpp
template<class Engine, size_t p, size_t r>
class discard_block_engine {
public:
// types
using result_type = typename Engine::result_type;

// engine characteristics
static constexpr size_t block_size = p;
static constexpr size_t used_block = r;
static constexpr result_type min() { return Engine::min(); }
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
};
```
