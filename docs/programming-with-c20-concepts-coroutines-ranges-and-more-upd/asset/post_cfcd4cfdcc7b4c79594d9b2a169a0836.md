
## 5.6.3 Formatting the time

We are doing great so far, but what would be a log message without a time stamp? From what you have seen so far, how hard will adding a timestamp using std::format be? The answer is a piece of cake. Below, you see code that adds a timestamp.

```
void vlog(std::string_view fmt, std::format_args& args)
{
    const auto t = GetTime();
    std::clog << std::format("[{:%Y-%m-%d %H:%M:%S}] "sv, t)
              << std::vformat(fmt, args);
}
```

Yes, we can use chrono types and supply format specifiers to these types to format the output with std::format.

![](img/635f34fb26e1a64d26e9e1f28a5b522d_173_0.png)

The date/time format specifiers used there are compatible with those from other languages. I assume some of you found the entire std::format syntax familiar. The reason is that the syntax is mainly borrowed from Python, but C# has some equivalent way of formatting strings.

- **Cliff notes**
  - std::format gives us type-safe formatting with the clarity of a format string. We can use iostream to output the result.
  - Formatting arguments can be reused.
  - With std::format_to_n, we can format string into an existing buffer without additional memory allocations.
  - Use std::format_to_n only with std::back_inserter to prevent buffer overflows.
  - Custom type can be registered to std::format by specializing std::formatter<T>.
  - We can have a rich set of custom specifiers.

## Chapter 6

### Three-way comparisons: Simplify your comparisons

The previous chapters have shown some of the enormous improvements provided by C++20. In this chapter, I present the new spaceship operator, which helps us write less code when defining comparisons. Writing comparisons becomes more manageable and, by default, more correct.

The name spaceship comes from this operator’s appearance: <=>. The operator looks like one of those star-fighters in a famous space-movie series. The operator is not entirely new; it is available in other languages. For C++, it helps to follow the principle of writing less code and let the compiler do the work.

C++ is a language that allows a developer to write less code. For example, we need not write this before every method or for every member access. Calls to the constructors and destructors happen automatically in the background according to some rules. With C++11’s =default, we can request the compiler’s default implementation for special member functions, even if, under normal circumstances, the compiler would not do so. Not having to write special member functions, as simple as a default constructor can be, is something I consider highly valuable.

There was at least one dark corner where the compiler did not help us to the same extent. However we had a class that required comparison operators in the past, we were required to provide an implementation. Sure, if there was some special business going on, then it was sensible to do so. The compiler could not know that. However, consider a basic case where you needed to provide an operator== which did something special. For consistency reasons, you usually would have also provided operator!=. But what was this implementation? Well, in all cases I can remember, the implementation was this:

```
bool operator!=(const T& t) { return !(*this == t); }
```

Isn't that a little sad? That is not special code. It is absolutely trivial but must be written, reviewed, and maintained. Let's see how C++20 tackles this corner.

### 6.1 Writing a class with equal comparison

Let's start by imagining we have to write some kind of medical application. You are identified by a unique Medical Record Number (MRN) whenever you enter a hospital. This number is used to identify you during your entire stay because your full name may not be unique. That is even true for my name, which is not common in Germany. The same goes for my brother. We focus on the implementation of an MRN class. At this point, we do not care about all the access functions. Just a class with a data member holding the actual value. It shall be default-constructible and constructible by a uint64_t, the internal type of the MRN where the value is stored. Implementing a class MedicalRecordNumber can be like this:

```cpp
class MedicalRecordNumber {
public:
    MedicalRecordNumber() = default;
    explicit MedicalRecordNumber(uint64_t mrn)
        : mMRN(mrn)
    {}

private:
    uint64_t mMRN;
};
```

![](img/635f34fb26e1a64d26e9e1f28a5b522d_176_0.png)

Of course, we want two MRNs to be comparable to each other. They can either be equal, which means it is the same patient, or not equal, if the two numbers belong to different patients. There should be no ordering between different MRNs since they are generated in an unknown order to prevent malicious actions. As defined so far, objects of the class cannot be compared with anything. The following trivial code, which tests whether two objects represent the same person, fails to compile:

```cpp
const MedicalRecordNumber mrn0{};
const MedicalRecordNumber mrn1{3};
const bool sameMRN = mrn0 == mrn1;
```

The compiler does not know how to compare MedicalRecordNumber with MedicalRecordNumber. Adding the member function operator== inside the class makes the previous example work:

```cpp
bool operator==(const MedicalRecordNumber& other) const
{
    return other.mMRN == mMRN;
}
```

With that, the former comparison works. But to make not equal (!=) work as well, we have to provide an operator for that too:

```cpp
bool operator!=(const MedicalRecordNumber& other) const
{
    return !(other == *this);
}
```

### 6.1.1 Comparing different types

What we have done so far, adding and implementing operator==, is still simple. Let's say that the MRN should also be comparable to a plain uint64_t. This requires us to write yet another pair of equality operators. However, this is not all. Let's think about which comparison combinations we can have. We want to compare an MRN object with the plain type uint64_t. How about the other way around? Sure, that should work as well. This is consistent behavior. Speaking in code, the following should compile:

```cpp
const bool sameMRN = mrn0 == 3ul;
const bool sameMRN = 3ul == mrn0;
```

That means we need to add 4 more (2 for ==, 2 for !=) functions to our class, adding up to 6 total methods exclusively for equality comparisons. Two for == and two for !=. We end up with this:

### The initial member functions

```cpp
bool operator==(const MedicalRecordNumber& other) const
{
    return mMRN == other.mMRN;
}

bool operator!=(const MedicalRecordNumber& other) const
{
    return !(*this == other);
}
```

### The additional overloads for uint64_t

```cpp
friend bool operator==(const MedicalRecordNumber& rec,
                       const uint64_t&    num)
{
    return rec.mMRN == num;
}

friend bool operator!=(const MedicalRecordNumber& rec,
                       const uint64_t&    num)
{
    return !(rec == num);
}
```

### The additional overloads with swapped arguments for uint64_t

```cpp
friend bool operator==(const uint64_t&    num,
                       const MedicalRecordNumber& rec)
{
    return (rec == num);
}

friend bool operator!=(const uint64_t&    num,
                       const MedicalRecordNumber& rec)
{
    return !(rec == num);
}
```

In addition to the two original methods 4, we needed two additional overloads 5, defined as friend-functions, plus two more overloads for swapped arguments 6. The boilerplate code just increased by a lot.

### The friend-trick

The reason for the friend-functions here is not simply to make == and != work, but also the comparison to uint64_t. Without this friend-trick, the following would compile:

```cpp
const bool sameMRN = mrn0 == 3ul;
```

but the other way around wouldn't:

```cpp
const bool sameMRN = 3ul == mrn0;
```

With the operators as friends taking two arguments, they are considered during Argument Dependent Lookup (ADL) because one of the comparison objects is of type MedicalRecordNumber.

### 6.1.2 Less hand-written code with operator reverse, rewrite and = default

Do you enjoy writing such code? At this point, we have 6 comparison functions, 4 of which are simple redirects. C++20 enables us to = default, which we gained with C++11, here as well, requesting the compiler to fill in the blanks. It makes this code much shorter:

```cpp
bool operator==(const MedicalRecordNumber& other) const =
    default;
bool operator==(const uint64_t& other) const
{
    return other == mMRN;
}
```

From six functions down to two, where we can request the compiler to provide one of the two functions for use by using = default. That is a reduction I consider absolutely worthwhile. But wait, did I cheat? What about the operator!=? They are missing, so I clearly cheated. We should need four functions instead, which would not be a considerable reduction. Plus, the friend-trick is gone, so clearly this code should not work as before. The good news is I did not cheat, and the code works exactly as before. In C++20, we only need the two functions provided in Listing 6.5, period. The reasons for it are two new abilities of the compiler operator reverse and rewrite, which are explained in detail in §6.6 on page 192. Without knowing more
