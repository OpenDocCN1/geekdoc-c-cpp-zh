
In the case of integer types, the type with the largest rank is chosen. For types with the same rank, the conversions are unsigned preserving.

Many processor instructions operate on values that have the same type (or at least are treated as if they did). C recognizes this fact and specifies how the operands are to be converted. This process also removes the need to enumerate the behavior for all possible permutations of operand type pairs.

### C90
The term *common real type* is new in C99; the equivalent C90 term was *common type*.

## Other Languages

The need to convert the operands to the same type is common to languages that have a large number of different arithmetic types. There are simply too many permutations of different operand pairs to want to enumerate, or expect developers to remember, the behavior for all cases. Some languages (e.g., PL/1) try very hard to implicitly convert the operands to the same type, without the developer having to specify any explicit conversions. Other languages (e.g., Pascal) enumerate a small number of implicit conversions and require the developer to explicitly specify how any other conversions are to be performed (by making it a constraint violation to mix operands having other type pairs).

### Common Implementations

On some processors arithmetic operations can produce a result that is wider than the original operands—for instance multiplying two 16-bit values to give a 32-bit result. In these cases C requires that the result be converted back to the same width as the original operands. Such processor instructions also offer the potential optimization of not performing the widening to 32 bits before carrying out the multiplication. Other operand/result sizes include 8/16 bits.

### Coding Guidelines

The C90 term *common type* is sometimes used by developers. Given that few developers will ever use complex types it is unlikely that there will be a general shift in terminology usage to the new C90 term.

Some developers make the incorrect assumption that if the two operands already have a common type, the usual arithmetic conversions are not applied. They forget about the integer promotions. For instance, two operands of type **short** are both promoted to **int** before the usual arithmetic conversions are applied.

Pointing out to developers that the integer promotions are always performed is a trickier issue (explicitly pointing out this case may prevent developers from making this assumption). Following the guideline on using a single integer type ensures that incorrect developer assumptions about this promotion do not affect the intended behavior.

## Example

```
1  unsigned char c1, c2, c3;
2
3  int f(void)
4  {
5    /*
6    * Experience shows that many developers expect the following additional and
7    * relational operations to be performed on character types, rather than int.
8    */
9    if ((c1 + c2) > c3)
10     c1 = 3;
11  }
```

> For the specified operands, each operand is converted, without change of type domain, to a type whose corresponding real type is the common real type.

This requirement means that the usual arithmetic conversions leave operands that have complex types as complex types and operands that have real types remain real types for the purposes of performing the operation. As well as saving the execution-time overhead on the conversion and additional work for the operator, this behavior helps prevent some unexpected results from occurring. The following example first shows the effects of a multiplication using the C99 rules:

$2.0 \times (3.0 + \infty i)$ $\Rightarrow$ $2.0 \times 3.0 + 2.0 \times \infty i$ (704.1) 
$\Rightarrow$ $6.0 + \infty i$ (704.2)

The result, $6.0 + \infty i$, is what the developer probably expected. Now assume that the usual arithmetic conversions were defined to change the type domain of the operands, a real type having $0.0i$ added to it when converting to a complex type. In this case, we get:

$2.0 \times (3.0 + \infty i)$ $\Rightarrow$ $(2.0 + 0.0i) \times (3.0 - \infty i)$ (704.3) 
$(2.0 \times 3.0 - 0.0 \times \infty) + (2.0 \times \infty + 0.0 \times 3.0)i$ $\Rightarrow$ $NaN + \infty i$ (704.4)

The result, $NaN + \infty i$, is probably a surprise to the developer. For imaginary types:
$2.0i \times (\infty + 3.0i)$ (704.5) 
leads to $NaN + \infty i$ in one case and $-6.0 + \infty i$ in the C99 case.

### C90

Support for type domains is new in C99.

### C++

The term *type domain* is new in C99 and is not defined in the C++ Standard.

The template class `complex` contain constructors that can be used to implicitly convert to the matching complex type. The operators defined in these templates all return the appropriate complex type. C++ converts all operands to a complex type before performing the operation. In the above example the C result is $6.0 + \infty i$, while the C++ result is $NaN + \infty i$.

### Other Languages

Fortran converts the operand having the real type to a complex type before performing any operations.

### Coding Guidelines

Support for complex types is new in C99, and at the time of this writing there is very little practical experience available on the sort of mistakes that developers make with it. An obvious potential misunderstanding would be to assume that if one operand has a complex type then the other operand will also be converted to the corresponding complex type. This thinking fits the pattern of the other conversions, but would be incorrect. Based on the same rationale as that given in the previous two sentences, the solution is training, not a guideline recommendation.

Unless explicitly stated otherwise, the common real type is also the corresponding real type of the result, whose type domain is the type domain of the operands if they are the same, and `complex` otherwise.

### Commentary

The only place where the standard *explicitly stated otherwise* is in the discussion of imaginary types in annex G. Support for such types, by an implementation, is optional. When one operand has a complex type and the other operand does not, the latter operand is not converted to a different type domain (although its real type may be changed by a conversion), so there is no common arithmetic type, only a common real type.

## 6.3.1.8 Usual arithmetic conversions

### C++

The **complex** specializations (26.2.3) define conversions for **float**, **double** and **long double** to complex classes. A number of the constructors are defined as **explicit**, which means they do not happen implicitly; they can only be used explicitly. The effect is to create a different result type in some cases. In **C++**, if the one operand does not have a complex type, it is converted to the corresponding complex type, and the result type is the same as the other operand having complex type. See footnote 51.

- footnote 51

### Other Languages

The result type being the same as the final type of the operands is true in most languages.

**706** This pattern is called the *usual arithmetic conversions*:

- usual arithmetic conversions

### Commentary

This defines the term *usual arithmetic conversions*. There are variations on this term used by developers; however, *arithmetic conversions* is probably the most commonly heard.

### Other Languages

The equivalent operations in Java are known as the *Binary Numeric Promotion*.

### Common Implementations

In some cases the standard may specify two conversions—an integer promotion followed by an arithmetic conversion. An implementation need not perform two conversions. The as-if rule can be used to perform a single conversion (if the target conversion has such an instruction available to it) provided the final result is the same.

### Coding Guidelines

The concept of usual arithmetic conversions is very important in any source that has operands of different types occurring together in the same expression. The guideline recommendation specifying use of a single integer type is an attempt to prevent this from occurring. The general issue of whether any operand that is converted should be explicitly cast, rather than implicitly converted, is discussed elsewhere.

- **681** object type only
  - **683** Operand convert automatically

**707** First, if the corresponding real type of either operand is **long double**, the other operand is converted, without change of type domain, to a type whose corresponding real type is **long double**.

- arithmetic conversions among double-long

### Commentary

If the other operand has an integer type, the integer promotions are not first applied to it.

- **673** integer promotions

### Other Languages

The operands having floating types takes precedence over those having integer types in all languages known to your author.

### Common Implementations

Processors often support an instruction for converting a value having a particular integer type to a floating representation. Implementations have to effectively promote integer values to this type before they can be converted to a floating type. Since the integer type is usually the widest one available, there is rarely an externally noticeable difference.

### Coding Guidelines

If both operands have a floating type, there is no loss of precision on the conversion.

- **685** float promoted to double or long double
  - **integer** conversion to floating

When an integer is converted to a real type, there may be some loss of precision. The specific case of integer-to-floating conversion might be considered different from integer-to-integer and floating-to-floating conversions for a number of reasons:

- There is a significant change of representation.
- **688** integer conversion to floating
