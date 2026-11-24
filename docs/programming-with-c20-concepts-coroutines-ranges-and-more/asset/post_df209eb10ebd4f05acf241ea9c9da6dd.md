
The date/time format specifiers used there are compatible with those from other languages. I assume some of you found the entire `std::format` syntax familiar. The reason is that the syntax is mostly borrowed from Python, but C# has some equivalent way of formatting strings.

## Cliff notes

- std::format gives us type-safe formatting with the clarity of a format string. We can use iostream to output the result.
- Formatting arguments can be reused.
- With std::format_to_n, we can format string into an existing buffer without additional memory allocations.
- Use std::format_to_n only with std::back_inserter to prevent buffer overflows.
- Custom type can be registered to std::format by specializing std::formatter<T>.
- We can have a rich set of custom specifiers.

## Chapter 6

### Three-way comparisons: Simplify your comparisons

The previous chapters have shown some of the enormous improvements provided by C++20. In this chapter, I present the new spaceship operator, which helps us write less code when defining comparisons. Writing comparisons becomes easier and, by default, more correct.

The name spaceship comes from how this operator looks: <=>. The operator looks like one of those star-fighters in a famous space-movie series. The operator is not something entirely new; something like it is available in other languages. For C++, it helps to follow the principle of writing less code and let the compiler do the work.

C++ is a language that allows a developer to write less code. For example, we need not write this before every method or for every member access. Calls to the constructors and destructors happen automatically in the background according to some rules. With C++11 = default, we can request the compiler’s default implementation for special member functions, even if under normal circumstances, the compiler would not do so. Not having to write special member functions, as simple as a default constructor can be, is something I consider highly valuable.

There was at least one dark corner where the compiler did not help us to the same extent. Whenever we had in the past a class that required comparison operators, we were required to provide an implementation. Sure, if there was some special business going on, then it was sensible to do so, the compiler could not know that. However, consider a basic case where you needed to provide an operator== which did something special. For consistency reasons, you usually would have provided operator != as well. But what was its implementation? Well, in all cases I can remember, the implementation was this:

```
bool operator==(const T& t) { return !(*this == t); }
```

Isn't that a little sad? That is not special code. It is absolutely trivial, but has to be written, reviewed and maintained. Let's see how C++20 tackles this corner.

### 6.1 Writing a class with equal comparison

Let's start with imagining we have to write some kind of medical application. Whenever you enter a hospital you are identified by a unique Medical Record Number (MRN). This number is used during your entire stay to identify you, because your full name may not be unique. That is even true for my name, which is not common in German. The same goes for my brother. We focus on the implementation of an MRN class. At this point, we do not care about all the access functions, just a class with a data member holding the actual value. It shall be default-constructible and constructible by a uint64_t which is the internal type of the MRN where the value is stored. Implementing a class MedicalRecordNumber can be like this:

```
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

Of course, we want two MRNs to be comparable to each other. They either be equal, which means it is the same patient, or not equal, if the two numbers belong to different patients. There should be no ordering between different MRNs, since they are generated in an unknown order to prevent malicious actions. Objects of the class, as defined so far, cannot be compared with anything. The following trivial code, which tests whether two objects represent the same person, fails to compile:

```
1 MedicalRecordNumber mrn0{};
2 MedicalRecordNumber mrn1{3};
3 const bool sameMRN = mrn0 == mrn1;
```

The compiler does not know how to compare MedicalRecordNumber with MedicalRecordNumber. Adding the member function operator== inside the class makes the previous example work.

```
1 bool operator==(const MedicalRecordNumber& other) const
2 {
3    return other.mMRN == mMRN;
4 }
```

With that, the former comparison works. But to make not equal (!=) work as well, we have to provide an operator for that too:

```
1 bool operator!=(const MedicalRecordNumber& other) const
2 {
3    return !(other == *this);
4 }
```

### 6.1 Comparing different types

What we have done so far, adding and implementing operator==, is still simple. Now, let’s say that the MRN should also be comparable to a plain uint64_t. This requires us to write yet another pair of equality operators. However, this is not all. Let’s think about which comparison combinations we can have. We would like to compare an MRN object with the plain type uint64_t. How about the other way around? Sure, that should work as well. This is consistent behavior. Speaking in code, the following should compile:

```cpp
const bool sameMRNA = mrn0 == 3ul;
const bool sameMRNB = 3ul == mrn0;
```

That means we need to add 4 more (2 for ==, 2 for !=) functions to our class, adding up to 6 total methods exclusively for equality comparisons. Two for == and two for !=. We end up with this:

```
A The initial member functions
bool operator==(const MedicalRecordNumber& other) const
{
    return mMRN == other.mMRN;
}

bool operator!=(const MedicalRecordNumber& other) const
{
    return !(*this == other);
}

B The additional overloads for uint64_t
friend bool operator==(const MedicalRecordNumber& rec,
                 const uint64_t&      num)
{
    return rec.mMRN == num;
}

friend bool operator!=(const MedicalRecordNumber& rec,
                 const uint64_t&      num)
{
    return !(rec == num);
}

C The additional overloads with swapped arguments for uint64_t
friend bool operator==(const uint64_t&      num,
                 const MedicalRecordNumber& rec)
{
    return (rec == num);
}

31 friend bool operator!=(const uint64_t& num,
32 const MedicalRecordNumber& rec)
33 {
34 return !(rec == num);
35 }
```

In addition to the two original methods ①, we needed two additional overloads defined as friend-functions, plus two more overloads for swapped arguments ②. The boiler-plate code just increased by a lot.

![](img/bbaff37bce544830ce49dff9e08d5e59_179_0.png)

### 6.1.2 Less hand-written code with operator reverse, rewrite and =default

Do you enjoy writing such code? At this point, we have 6 comparison functions from which 4 are simple redirects. C++20 enables us to apply `=default`, which we gained with C++11, here as well, requesting the compiler to fill in the blanks. It makes this code much shorter:

```
1 bool operator==(const MedicalRecordNumber& other) const =
2 default;
3 bool operator==(const uint64_t& other) const
4 {
5 return other == mMRN;
6 }
```

That is a reduction I consider absolutely worthwhile. But wait, did I cheat? What about the operator!=, they are missing, so I clearly cheated, and we should need four functions instead, which would not be a big reduction. Plus the friend-trick is gone, so clearly this code should not work as before. The good news is, I did not cheat, and the code works exactly as before. In C++20, we only need the two functions provided in Listing 6.5 on page 179, period. The reasons for it are two new abilities of the compiler operator reverse and rewrite, which are explained in detail in §6.6 on page 192. Without knowing more about these two abilities, you are already good to go and write your reduced equality comparisons.

### 6.2 Writing a class with ordering comparison, pre C++20

In the sections before we looked at equality comparison, which is one part. Sometimes we need more than to check for equality, we like to order things. Every time we need to sort unique objects of a class, it involves the operators <, >, <=, >= and the equality comparisons == and != to establish an order between objects which are sorted.

Sticking with the example to write a medical application, think about a class that represents a patient name. Names are comparable to each other. They can be equal (or not) and sorted alphabetically. In our case, the names are stored in a class String which is a wrapper around a char array, and it should offer ordering comparison. It does its job by sticking to pointer to the actual string containing the name and its length. Our class is called String class with a constructor that takes a char array. The length is determined by a constructor template. To fulfill the requirements of the patient name, this class should be comparable for equality and provide ordering such that for two String-instances, we can figure out which is the greater one, or if they are the same.

As you can see and might have experienced yourself, we need to implement all six comparison functions in order to achieve this. A common approach here is to have one function which does the actual comparison, let’s name it Compare. It returns Ordering, a type with three different values, less (-1), equal (0), or greater (1). These three values are the reason for another name of the spaceship operator, this is
