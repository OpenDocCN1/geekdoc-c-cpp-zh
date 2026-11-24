```
resultNum = numerator * f.denominator + denominator * f.numerator;
resultDenom = denominator * f.denominator;
[result setTo: resultNum over: resultDenom];
[result reduce];
return [result autorelease];
}
-(Fraction *) subtract: (Fraction *) f
{
// to sub two fractions:
// a/b - c/d = ((a*d) - (b*c)) / (b * d)
Fraction *result = [[Fraction alloc] init];
int resultNum, resultDenom;
resultNum = numerator * f.denominator - denominator * f.numerator;
resultDenom = denominator * f.denominator;
[result setTo: resultNum over: resultDenom];
[result reduce];
return [result autorelease];
}
-(Fraction *) multiply: (Fraction *) f
{
Fraction *result = [[Fraction alloc] init];
[result setTo: numerator * f.numerator over: denominator
* f.denominator];
[result reduce];
return [result autorelease];
}
-(Fraction *) divide: (Fraction *) f
{
Fraction *result = [[Fraction alloc] init];
[result setTo: numerator * f.denominator over: denominator * f.numerator];
[result reduce];
return [result autorelease];
}
-(void) reduce
{
int u = numerator;
int v = denominator;
int temp;
if (u == 0)
return;
else if (u < 0)
u = -u;
```