```
usingBlock: ^(NSTextCheckingResult *match,
NSMatchingFlags flags, BOOL *stop){
NSRange range = match.range;
// Perform some action on the range
]);
```

# Data Detectors

The NSDataDetector class is a subclass of NSRegularExpression. Data detectors allow you to search for well-defined data types, including dates, addresses, URL links, phone numbers, and transit information, using Apple’s fully tested algorithms instead of trying to create your own regular expressions. Even better, they’re localized!

Take the same approach shown previously for enumerating regular expressions. This code snippet searches for links (URLs) and phone numbers:

```
NSError *error = NULL;
NSDataDetector *detector = [NSDataDetector dataDetectorWithTypes:
NSTextCheckingTypeLink|NSTextCheckingTypePhoneNumber
error:error];

// Enumerate over a string
(detector enumerateMatchesInString:text options:0 range:fullRange
usingBlock:^(NSTextCheckingResult *match,
NSMatchingFlags flags, BOOL *stop){
NSRange range = match.range;
// Perform some action on the range
]);
```

The checks are built around the NSTextCheckingResult class. This class describes items that match the data detector’s content discovery. The kinds of data detectors supported by iOS are going to grow over time. For now, they are limited to dates (NSTextCheckingTypeDate), addresses (NSTextCheckingTypeAddress), links (NSTextCheckingTypeLink), phone numbers (NSTextCheckingTypePhoneNumber), and transit info like flight information (NSTextCheckingTypeTransitInformation). Hopefully, this list will expand to include common stock symbols, UPS/FedEx shipping numbers, and other easily recognized patterns.

# Using Built-in Type Detectors

UITextViews and UIWebViews offer built-in data type detectors, including phone numbers, HTTP links, and so forth. Set the dataDetectorTypes property to allow the view to automatically convert pattern matches into clickable URLs that are embedded into the view’s text. Legal types include addresses, calendar events, links, and phone numbers. Use UIDataDetectorTypeAll to match all supported types or use UIDataDetectorTypeNone to disable pattern matching.