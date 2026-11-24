```
```objective-c
-(Fraction *) sub: (Fraction *) f
{
  // To sub two fractions:
  // a/b - c/d = ((a*d) - (b*c)) / (b * d)

  Fraction *result = [[Fraction alloc] init];

  result.numerator = (self.numerator * f.denominator) -
  (self.denominator * f.numerator);
  result.denominator = self.denominator * f.denominator;
  [result reduce];

  return result;
}
```
```

```
```objective-c
-(Fraction *) mul: (Fraction *) f
{
  Fraction *result = [[Fraction alloc] init];

  result.numerator = self.numerator * f.numerator;
  result.denominator = self.denominator * f.denominator;
  [result reduce];

  return result;
}
```
```

```
```objective-c
-(Fraction *) div: (Fraction *) f
{
  Fraction *result = [[Fraction alloc] init];
```
```