
```
}
-(void) list
{
    NSLog (@"=========== Contents of: %@ ===========", bookName);
    for ( AddressCard *theCard in book )
        NSLog (@"%*20s %-32@", [theCard.name UTF8String],
               [theCard.email UTF8String]);
    NSLog (@"=========================================");
}
// lookup address card by name – assumes an exact match
-(AddressCard *) lookup: (NSString *) theName
{
    for ( AddressCard *nextCard in book )
        if ( [nextCard.name caseInsensitiveCompare: theName] == NSOrderedSame )
            return nextCard;
    return nil;
}
-(void) dealloc
{
    [bookName release];
    [book release];
    [super dealloc];
}
-(void) encodeWithCoder: (NSCoder *) encoder
{
    [encoder encodeObject:bookName forKey: @"AddressBookBookName"];
    [encoder encodeObject:book forKey: @"AddressBookBook"];
}
-(id) initWithCoder: (NSCoder *) decoder
{
    bookName = [[decoder decodeObjectForKey: @"AddressBookBookName"] retain];
    book = [[decoder decodeObjectForKey: @"AddressBookBook"] retain];
    return self;
}
```

## 574 Appendix C Address Book Source Code

```
// Method for NSCopying protocol

-(id) copyWithZone: (NSZone *) zone
{
    AddressBook *newBook = [[self class] allocWithZone: zone];

    [newBook initWithName: bookName];
    [newBook setBook: book];
    return newBook;
}
@end
```

## Appendix D Resources

This appendix contains a selective list of resources you can turn to for more information. Some of the information might be on your system, online at a Web site, or available from a book. We've compiled resources for C language, Objective-C, Cocoa, and iPhone/iTouch programming. This list gives you a good starting point to help you locate whatever it is you're looking for.

### Answers to Exercises, Errata, and Such

You can visit the publisher's Web site www.informit.com/register to get answers to exercises and errata for this book.

### Objective-C Language

Following is a list of resources you can turn to for more information about the Objective-C language.

#### Books

- The Objective-C 2.0 Programming Language—Apple Computer, Inc., 2008—This is the best reference available on Objective-C language and is a good book for you to read after completing this one. You can get to this text either through Xcode's Help->Documentation window or directly online at Apple's Web site. Here is the online link for the pdf version of this text: http://developer.apple.com/documentation/Cocoa/Conceptual/ObjectiveC/ObjC.pdf.
- Object-Oriented Programming: An Evolutionary Approach, Second Edition. Brad Cox and Andy Novobilski. Addison-Wesley, 1991—This is the basic book about Objective-C, coauthored by Brad Cox, the designer of the language.
- Objective-C Pocket Reference—Andrew M. Duncan. O'Reilly Associates Inc., 2003—This is a terse reference for the Objective-C language.

#### Websites

- http://developer.apple.com/documentation/Cocoa/ObjectiveCLanguage.date.html—
  The part of the Apple Web site devoted to Objective-C language. Contains, among
  other things, online documentation, sample code, and technical notes.

### C Programming Language

Because C is the underlying programming language, you might want to study it in more depth. The language has been around for more than 25 years, so there's certainly no dearth of information on the subject.

#### Books

- Programming in C, Third Edition. Stephen Kochan. Sams Publishing, 2004—This is the first book I wrote (way back when), revised several times along the way. This is a tutorial, but it covers in greater detail many of the language features that were lumped together in Chapter 13, “Underlying C Language Features.”
- The C Programming Language, Second Edition. Brian W. Kernighan and Dennis M. Ritchie. Prentice Hall, Inc., 1988—This has always been the bible as far as a reference for the language. It was the first book written about C and was cowritten by Dennis Ritchie, who created the language.
- C: A Reference Manual, Fifth Edition. Samuel P. Harbison, III and Guy L. Steele, Jr. Prentice Hall, 2002—Another excellent reference book for C programmers.

### Cocoa

If you are serious about application development under Mac OS X, you need to learn how to program with Cocoa. Many books are available on Cocoa, with new ones being published all the time. You can type in "Cocoa" in amazon.com's search window to see what pops up. The following are just a few of the books available.

#### Books

- Introduction to Cocoa Fundamentals Guide.Apple Computer, Inc., 2007—This is an excellent text covering application development with Cocoa. You can access it from Xcode's Documentation window.You can access it online and get a pdf version from here: http://developer.apple.com/documentation/Cocoa/Conceptual/CocoaFundamentals/CocoaFundamentals.pdf.
- Cocoa Programming for Mac OS X,Third Edition.Aaron Hillegas, Addison-Wesley, 2008—A good introduction to Cocoa written in an easy-to-read style.
- Cocoa in a Nutshell.Michael Beam and James Duncan Davidson. O'Reilly & Associates, Inc., 2003—This is a reference resource for the many different classes and methods that are part of the Cocoa development system.
- Learning Cocoa with Objective-C, Second Edition.James Duncan Davidson and Apple Computer, Inc. O'Reilly & Associates, Inc., 2002—This is an introductory book on Cocoa programming.

#### Websites

- http://developer.apple.com/cocoa/—Apple's main Web site for Cocoa developers includes documentation, sample code, technical notes, and a wealth of information.
- http://www.cocoadevcentral.com/—This is a Web site designed to help people learn how to program in Cocoa with Objective-C.
- http://www.cocoadev.com/—This is an open Web site that can be edited by anyone. There's a lot of good information to be found here.

### iPhone and iTouch Application Development

The popularity of the iPhone will surely result in a stream of titles related to application development for this device. Here are a few of the titles that were published or announced at the time this book went to press.

#### Books

- iPhone OS Programming Guide.Apple Computer, Inc., 2008—This is an excellent text covering application development for the iPhone.You can access it from Xcode's Documentation window.You can access it online and get a pdf version from here: http://developer.apple.com/iphone/library/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/iPhoneAppProgrammingGuide.pdf.
- The iPhone Developer's Cookbook: Building Applications with the iPhone SDK.Erica Sadun. Addison-Wesley Professional, 2008—Offers recipes for writing different types of iPhone applications.
- Beginning iPhone Development: Exploring the iPhone SDK.Dave Mark. Apress, 2008—An introductory text on writing applications for the iPhone and iTouch.
- iPhone Application Development: Building Applications for the AppStore.Jonathan Zdziarski, 2009, O'Reilly Media, Inc., 2002—Not yet published at the time this book went to press.

#### Websites

- http://developer.apple.com/iphone/—Apple's main Web site for iPhone developers (known as the iPhone DevCenter). Here you can find documentation, tutorial videos, sample code, technical notes, and a wealth of information.You can also download the iPhone SDK from here.
- http://www.iphonedevcentral.org/—This is a Web site offering free tutorials and a forum for exchanging ideas and asking questions.
