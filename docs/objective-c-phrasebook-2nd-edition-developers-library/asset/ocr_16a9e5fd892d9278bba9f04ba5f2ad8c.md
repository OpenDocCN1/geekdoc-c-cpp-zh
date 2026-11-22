# Performing Decimal Arithmetic

```
NSDecimalNumber *one =
    [NSDecimalNumber one];
NSDecimalNumber *fortyTwo =
    [NSDecimalNumber decimalNumberWithString: @"42"]
    ;

NSDecimalNumber *sum =
    [one decimalNumberByAdding: fortyTwo];
NSDecimalNumber *accumulator = [sum decimalValue];
NSDecimalNumber *temp = [fortyTwo decimalValue];
NSDecimalNumber *multiplier = &accumulator, &
    temp, NSRoundPlain);
temp = [one decimalValue];
NSDecimalNumber *multiplyBy: &accumulator, &temp,
    NSRoundPlain);
NSDecimalNumber *result =
    [NSDecimalNumber decimalNumberWithDecimal:
    accumulator];
```

From: decimal.m

C gives you two options for working with
numbers: integers and floating-point values.
Floating-point values are made of two
components: a mantissa and an exponent.
Their value is two to the power of the exponent,
multiplied by the mantissa.

The problem with floating-point values is that
they are binary. This means that their precision
is defined in terms of binary digits, which is
not always what you want. For a financial
application, for example, you may need to store
amounts to exactly four decimal places. This is
not possible with floating-point values; a value
such as 0.1 cannot be represented by any finite