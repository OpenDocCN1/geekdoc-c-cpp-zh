# Listing 15-1: Using plists

```
#import <Foundation/Foundation.h>
#import "Destination.h"

int main (int argc, const char * argv[]) {
    @autoreleasepool {
    NSString* appDataPath =
    @"/Users/Karl/Desktop/Example 15A/AppData.plist";
    NSMutableDictionary* appDictionary =
    [[NSMutableDictionary alloc] initWithContentsOf
    File:appDataPath];
    NSString* europeSymbol = [[NSString alloc]
    initWithFormat:@"%C",];
    [appDictionary valueForKey:@"Europe"];
    NSString* englandSymbol = [[NSString alloc]
    initWithFormat:@"%C",];
    [appDictionary valueForKey:@"England"]];
    NSString* europeText = [[NSString alloc]
    initWithFormat:@"%@%@", @"Europe"];
    Destination* europe = [[Destination alloc]
    initWithCountry:europeText andBudget:1000.00
    withExchangeRate:1.25];
    NSString* englandText = [[NSString alloc]
    initWithFormat:@"%@%@", @"England"];
    Destination* england = [[Destination alloc]
    initWithCountry:englandText andBudget:2000.00
    withExchangeRate:1.50];
    for (int n = 1; n < 2; n++) {
    double transaction = n*100.00;
    // NSLog(@"Sending a $.2f cash transaction",
    transaction);
    NSLog(@"Sending a $.2f cash transaction",
    transaction);
    [europe spendCash:transaction];
    // NSLog(@"Remaining budget: $.2f, [europe leftToSpend]);
    NSLog(@"Remaining budget: $.2f, [europe
    leftToSpend]);
    // NSLog(@"Sending a $.2f cash transaction",
    transaction);
    NSLog(@"Sending a $.2f cash transaction",
    transaction);
    [england spendCash:transaction];
    }
}
```