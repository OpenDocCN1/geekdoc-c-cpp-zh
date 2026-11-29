
```
11        }
12    return result;
13  }
```

which takes account of the rounding properties of floating-point operations to deliver a final result that contains significantly less rounding error than the simple iterative addition. The correct operation of this summation formula also requires the translator to be aware that algebraic identities that might apply to integer objects, allowing most of the body of the loop to be optimized away, do not apply to floating-point objects.

### Usage

In theory it is possible to measure the accuracy required/expected by an application. However, it is not possible to do this automatically — it requires detailed manual analysis. Consequently, there are no usage figures for this sentence (because no such analyses have been carried out by your author for any of the programs in the measurement set).

## 347 The implementation may state that the accuracy is unknown.

### Commentary

It is not always possible for an implementation to give a simple formula for the accuracy of its floating-point arithmetic operations, or the accuracy of the `<math.h>` functions. A variety of different implementation techniques may be applied to each floating-point operation[10^4, 10^52] and to the `<math.h>` functions. The accuracy in individual cases may be known. But a complete specification for all cases may be sufficiently complex that a vendor chooses not to specify any details.

### C++

The C++ Standard does not explicitly give this permission.

### Other Languages

Most languages don't get involved in this level of detail. However, Ada specifies a sophisticated model of accuracy requirements on floating point operations.

### Common Implementations

No vendors known to your author state that the accuracy is unknown.

### Coding Guidelines

How such a statement in an implementation's documentation should be addressed is a management issue and is outside the scope of these guidelines.

## 348 All integer values in the `<float.h>` header, except `FLT_ROUNDS`, shall be constant expressions suitable for use in `#if` preprocessing directives;

### Commentary

This is a requirement on the implementation. It is more restrictive than simply requiring an integer constant expression. The cast and `sizeof` operators cannot appear in `#if` preprocessing directives, although they can appear within a constant expression.

`FLT_ROUNDS` may be an expression whose value varies at execution time, through use of the `fesetround` library function.

### C90

> > Of the values in the `<float.h>` header, `FLT_RADIX` shall be a constant expression suitable for use in `#if` preprocessing directives.

C99 requires a larger number of values to be constant expressions suitable for use in a `#if` preprocessing directive and in static and aggregate initializers.

### C++

The requirement in C++ only applies if the header **<cfloat>** is used (17.4.1.2p3). While this requirement does not apply to the contents of the header **<float.h>**, it is very likely that implementations will meet it and no difference is flagged here. The namespace issues associated with using **<cfloat>** do not apply to names defined as macros in C (17.4.1.2p4).

> All object-like macros defined by the Standard C library and described in this clause as expanding to integral constant expressions are also suitable for use in #if preprocessing directives, unless explicitly stated otherwise.

The C++ wording does not specify the C99 Standard and some implementations may only support the requirements specified in C90.

### Common Implementations

This statement was true of some C90 implementations. But, there were many implementations that defined the *_MAX macros in terms of external variables, so the *_MAX macros were not usable in static or aggregate initializers. Exact figures are hard to come by, but perhaps 50% of C90 implementations did not use constant expressions.[1412]

### Coding Guidelines

It will take time for implementations to migrate to C99. The extent to which a program relies on a C99 translator being available is outside the scope of these coding guidelines.

### Example

```
1  #include <float.h>
2
3  #if FLT_RADIX == 10 /* A suitable constant in C90 and C99. */
4  #endif
5
6  #if FLT_DIG == 5 /* Not required to be conforming in C90. */
7  #error This is not a C99 conforming implementation
8  #endif
```

all floating values shall be constant expressions.

### Commentary

This is a requirement on the implementation. It ensures that floating values can be used as initializers for objects defined with static storage duration.

### C90

> all other values need not be constant expressions.

This specification has become more restrictive, from the implementations point of view, in C99.

### C++

It is possible that some implementations will only meet the requirements contained in the C90 Standard.

### Common Implementations

This C99 requirement was met by many C90 implementations.

### Coding Guidelines

It will take time for implementations to migrate to C99. The extent to which a program relies on a C99 translator being available is outside the scope of these coding guidelines.

## 350 All except DECIMAL_DIG, FLT_EVAL_METHOD, FLT_RADIX, and FLT_ROUNDS have separate names for all three floating-point types.

### Commentary

DECIMAL_DIG applies to “... the widest supported floating type ...”. One of the floating types has to be selected; there cannot be three widest types. It is the type **long double**, even if an implementation supports a floating type with more precision as an extension (the standard requires it to be one of the types it specifies, and is silent on the issue of additional floating-point types provided by the implementation, as an extension).
The fact that the three FLT_* macros have a single value for all three floating-point types implies a requirement that the floating-point evaluation method, radix, and rounding behavior be the same for these floating-point types, which is also required in IEC 60559.

### C90

Support for DECIMAL_DIG and FLT_EVAL_METHOD is new in C99. The FLT_EVAL_METHOD macro appears to add functionality that could cause a change of behavior in existing programs. However, in practice it provides access to information on an implementation’s behavior that was not previously available at the source code level. Implementations are not likely to change their behavior because of this macro, other than to support it.

### C++

It is possible that some implementations will only meet the requirements contained in the C90 Standard.

### Common Implementations

For those processors containing more than one floating-point unit (e.g., Intel Pentium with SSE extensions, [636] AMD Athlon with 3Dnow!, [1350] and PowerPC with AltiVec support[988]) implementations may choose to evaluate some expressions in different units. Such implementations may then support more than one name/value for some of these macros; for instance, the evaluation method each representing the characteristics of a different floating-point unit.

1147 multiply always truncate

## 351 The floating-point model representation is provided for all values except FLT_EVAL_METHOD and FLT_ROUNDS.

### Commentary

That is, the characteristics of the model used to define floating types does not include FLT_EVAL_METHOD or FLT_ROUNDS as one of its parameters. The standard lists the possible values for these macros and their meaning separately. The actual values used are implementation-defined. These two macros correspond to two classes of implementation-defined behavior described by the IEC 60559 Standard.
The IEC 60559 Standard also allows implementations latitude in how some constructs are performed. These macros give software developers explicit control over some aspects of the evaluation of arithmetic operations.

### C90

Support for FLT_EVAL_METHOD is new in C99.

### C++

It is possible that some implementations will only meet the requirements contained in the C90 Standard.

### Coding Guidelines

Educating developers about the availability of these options and their implications is outside the scope of these coding guidelines. A statement of the form “It is possible to obtain different results, using the same expression, operand values and compiler, between different IEC 60559 implementations or even the same implementation operating in a different mode.” might be used as an introductory overview of floating point.

330 floating types
characteristics
FLT_EVAL_METHOD
FLT_ROUNDS

## 352 The rounding mode for floating-point addition is characterized by the implementation-defined value of FLT_ROUNDS.<sup>18)</sup>
