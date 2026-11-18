template <class Sseq> explicit X(Sseq& q);
is called with a type Sseq that does not qualify as a seed sequence, then this constructor shall not participate in overload resolution;

+   (7.2) — if the member function
+   template <class Sseq> void seed(Sseq& q);
+   is called with a type Sseq that does not qualify as a seed sequence, then this function shall not participate in overload resolution.

The extent to which an implementation determines that a type cannot be a seed sequence is unspecified, except that as a minimum a type shall not qualify as a seed sequence if it is implicitly convertible to X::result_type.

# 29.6.3.1 Class template linear_congruential_engine [rand.eng.lcong]

1 A linear_congruential_engine random number engine produces unsigned integer random numbers. The state x_i of a linear_congruential_engine object x is of size 1 and consists of a single integer. The transition algorithm is a modular linear function of the form TA(x_i) = (a · x_i + c) mod m; the generation algorithm is GA(x_i) = x_{i+1}.

```
template<class UIntType, UIntType a, UIntType c, UIntType m>
class linear_congruential_engine {
public:
// types
using result_type = UIntType;
// engine characteristics
static constexpr result_type multiplier = a;
static constexpr result_type increment = c;
static constexpr result_type modulus = m;
static constexpr result_type min() { return c == 0u ? 1u : 0u; }
static constexpr result_type max() { return m - 1u; }
static constexpr result_type default_seed = 1u;
// constructors and seeding functions
explicit linear_congruential_engine(result_type s = default_seed);
template<class Sseq> explicit linear_congruential_engine(Sseq& q);
void seed(result_type s = default_seed);
template<class Sseq> void seed(Sseq& q);
// generating functions
result_type operator()();
void discard(unsigned long long z);
};
```

+   2 If the template parameter m is 0, the modulus m used throughout this section 29.6.3.1 is numeric_limits<result_type>::max() plus 1. [Note: m need not be representable as a value of type result_type. —end note]

+   3 If the template parameter m is not 0, the following relations shall hold: a < m and c < m.

+   4 The textual representation consists of the value of x_i.

+   5 explicit linear_congruential_engine(result_type s = default_seed);
+   Effects: Constructs a linear_congruential_engine object. If c mod m is 0 and s mod m is 0, sets the engine's state to 1, otherwise sets the engine's state to s mod m.