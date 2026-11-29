This requirement means that the usual arithmetic conversions leave operands that have complex types as 
complex types and operands that have real types remain real types for the purposes of performing the 
operation. As well as saving the execution-time overhead on the conversion and additional work for the 
operator, this behavior helps prevent some unexpected results from occurring. The following example first 
shows the effects of a multiplication using the C99 rules:

$2.0 \times (3.0 + \infty i)$ $\Rightarrow$ $2.0 \times 3.0 + 2.0 \times \infty i$ (704.1) 
$\Rightarrow$ $6.0 + \infty i$ (704.2)

The result, $6.0 + \infty i$, is what the developer probably expected. Now assume that the usual arithmetic 
conversions were defined to change the type domain of the operands, a real type having $0.0i$ added to it when 
converting to a complex type. In this case, we get:

$2.0 \times (3.0 + \infty i)$ $\Rightarrow$ $(2.0 + 0.0i) \times (3.0 - \infty i)$ (704.3) 
$(2.0 \times 3.0 - 0.0 \times \infty) + (2.0 \times \infty + 0.0 \times 3.0)i$ $\Rightarrow$ $Na N + \infty i$ (704.4)

The result, $Na N + \infty i$, is probably a surprise to the developer. For imaginary types:
$2.0i \times (\infty + 3.0i)$ (704.5) 
leads to $Na N + \infty i$ in one case and $-6.0 + \infty i$ in the C99 case.

# C90

Support for type domains is new in C99.

# C++

The term *type domain* is new in C99 and is not defined in the C++ Standard.

The template class `complex` contain constructors that can be used to implicitly convert to the matching 
complex type. The operators defined in these templates all return the appropriate complex type. 
C++ converts all operands to a complex type before performing the operation. In the above example the C 
result is $6.0 + \infty i$, while the C++ result is $Na N + \infty i$.

# Other Languages

Fortran converts the operand having the real type to a complex type before performing any operations.

# Coding Guidelines

Support for complex types is new in C99, and at the time of this writing there is very little practical experience 
available on the sort of mistakes that developers make with it. An obvious potential misunderstanding would 
be to assume that if one operand has a complex type then the other operand will also be converted to the 
corresponding complex type. This thinking fits the pattern of the other conversions, but would be incorrect. 
Based on the same rationale as that given in the previous two sentences, the solution is training, not a 
guideline recommendation.

Unless explicitly stated otherwise, the common real type is also the corresponding real type of the result, 
whose type domain is the type domain of the operands if they are the same, and `complex` otherwise.

# Commentary

The only place where the standard *explicitly stated otherwise* is in the discussion of imaginary types in annex 
G. Support for such types, by an implementation, is optional. When one operand has a complex type and the 
other operand does not, the latter operand is not converted to a different type domain (although its real type 
may be changed by a conversion), so there is no common arithmetic type, only a common real type.