```
return denominator;
}
-(double) convertToNum
{
    if (denominator != 0)
        return (double) numerator / denominator;
    else
        return 0.0;
}
@end

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    Fraction *aFraction = [[Fraction alloc] init];
    Fraction *bFraction = [[Fraction alloc] init];

    [aFraction setNumerator: 1]; // 1st fraction is 1/4
    [aFraction setDenominator: 4];

    [aFraction print];
    NSLog (@" = ");
    NSLog (@"%g", [aFraction convertToNum]);

    [bFraction print]; // never assigned a value
    NSLog (@" = ");
    NSLog (@"%g", [bFraction convertToNum]);

    [aFraction release];
    [bFraction release];

    [pool drain];

    return 0;
}
```

# Program 6.2 Output

1/4
=
0.25
0/0
=
0