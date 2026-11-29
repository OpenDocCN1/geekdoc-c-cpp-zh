```
// Add segmented control with entry options
segmentedControl = [[UISegmentedControl alloc] initWithItems:
[@"ABC 123 2.42C" componentsSeparatedByString:@*"]];
segmentedControl.selectedSegmentIndex = 0;
[segmentedControl addTarget:self action:@selector(segmentChanged:)
forControlEvents:UIControlEventValueChanged];
self.navigationItem.titleView = segmentedControl;
}
@end
```

# Get This Recipe's Code

To find this recipe's full sample project, point your browser to https://github.com/erica/iOS-7-Cookbook and go to the folder for Chapter 6.

# Recipe: Detecting Text Patterns

Recipe 6-9 introduces ways to limit users to entering legal characters. From there, it’s just a short hop to matching user input against a variety of legal patterns. Consider a floating-point number. It might be described as an optional sign followed by a whole component followed by an optional decimal and then a fractional component. Or maybe the whole component should be optional but the sign mandatory.

Unfortunately, there are many standard ways of describing things, and those ways increase exponentially when you expand from simple numbers to phone numbers, e-mail addresses, and URLs. Apple has taken care of many of these for you, with its built-in data detector classes, but it often helps to know how to roll your own.

# Rolling Your Own Expressions

Some standards organizations have published descriptions of exactly what makes up a legal value. Enterprising developers have transformed many of those descriptions into fairly portable regular expressions. Consider the following regular expression definition of a floating-point number:

```
^[+-]?[0-9]*\.?[0-9]*$
```

It’s not a perfect definition, but for many purposes, it’s a pretty good one—and a flexible one to boot. It accepts a pretty good range of floating-point numbers with optional signs at the start. Admittedly, as presented, it won’t accept –.75, but it will also not accept ~, which I think offers a fair compromise because –0.75 isn’t too hard for the user to guess. Alternatively, you could use a set of regular expression checks and accept any positive result that occurs out of