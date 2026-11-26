# Working with Attributes for Declared Properties

After you start dealing with memory issues, you see one of the weaknesses of traditional declarations: It is not enough just to specify a type and identifier. When dealing with objects, you need to provide additional information such as how they will be managed in memory. The declared property syntax allows for attributes to be placed in parentheses, and you can use them to specify a number of attributes about the property you are declaring.

One property that is used with ARC is strong. You see it defined in “Setter Semantics” later in this hour. For now, just use it in your declaration as follows (this avoids a compiler error).

```
@property (strong) CurrencyConverter *currencyConverter;
```

# Using Declared Properties

Remember, if you are modifying legacy code, you need to add an @synthesize directive in your implementation file. By convention, it is placed at the top of the implementation file right after @implementation.

```
@synthesize myCurrencyConverter;
```

# Add a Property and a Method to Your Code

You can use declared properties in two ways. To explore those two ways, add a method to CurrencyCalculator and two properties to AppDelegate, as shown in the following steps:

+   1. Add a calculate method to CurrencyCalculator.h.

```
@interface CurrencyConverter : NSObject
- (void)calculate;
@end
```

+   2. You can add a shell of the method to the implementation in CurrencyCalculator.m.

```
@implementation CurrencyConverter
- (void)calculate {
}
@end
```