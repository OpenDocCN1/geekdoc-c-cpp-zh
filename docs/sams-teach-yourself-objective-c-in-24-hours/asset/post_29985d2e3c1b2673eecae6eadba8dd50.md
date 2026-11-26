
## Part V: Appendices

### APPENDIX A: C Syntax Summary 313

- Data Types 313

- Enumerated Type 313

- Struct Type 314

- Pointers 314

- Arrays 315

- Control Structures 315

- if Statements 315

- switch Statements 315

- Repeat Statements 316

### APPENDIX B: Apps, Packages, and Bundles 317

- Looking Inside a Project Bundle 317

- lproj Files 318

- Asset Catalogs 318

- plist Files 319

- Precompiled Header Files (.pch) 319

### APPENDIX C: Archiving and Packaging Apps for Development and Testing 321

- Archiving 321

## Index 325

## About the Author

Jesse Feiler is a developer and author. He has been an Apple developer since before it became fashionable, and has worked with mobile devices starting with Apple's Newton and continuing with the iOS products (iPhone, iPod touch, and iPad).

His books include Sams Teach Yourself Core Data in 24 Hours, Data-Driven iOS Apps for iPad and iPhone with FileMaker Pro, FileMaker Pro in Depth (Sams/Pearson), Database-Driven Web Sites (Harcourt), Learning iCloud Data Management (Addison Wesley/Pearson), and iOS App Development for Dummies (Wiley).

He has written about Objective-C and the Apple frameworks beginning with Rhapsody Developer's Guide (AP Professional) and Mac OS X Developer's Guide (Morgan Kaufmann).

He is the author of MinutesMachine, the meeting management software for iPad, as well as Saranac River Trail app for iPhone and iPad. There are more details at champlainarts.com.

A native of Washington DC, he has lived in New York City and currently lives in Plattsburgh, NY. He can be reached at northcountryconsulting.com.

## Acknowledgments

As always, Carole Jelen at Waterside Productions has provided help and guidance in bringing this book to fruition. At Pearson, Loretta Yates has helped move this book from an idea to an actual book. Along the way, the book and author have benefited from technical suggestions from Robert McGovern. The production staff kept the book on track and helped clarify text.

## We Want to Hear from You!

As the reader of this book, you are our most important critic and commentator. We value your opinion and want to know what we're doing right, what we could do better, what areas you'd like to see us publish in, and any other words of wisdom you're willing to pass our way.

We welcome your comments. You can email or write to let us know what you did or didn't like about this book—as well as what we can do to make our books better.

*Please note that we cannot help you with technical problems related to the topic of this book.*

When you write, please be sure to include this book's title and author as well as your name and email address. We will carefully review your comments and share them with the author and editors who worked on the book.

Email: consumer@samspublishing.com
Mail: Sams Publishing
ATTN: Reader Feedback
800 East 96th Street
Indianapolis, IN 46240 USA

## Reader Services

Visit our website and register this book at informit.com/register for convenient access to any updates, downloads, and errata that might be available for this book.

## Introduction

If you want to develop native apps for OS X or for iOS, the language in which you write them is Objective-C. (You can write web-based apps using Safari extensions and HTML5.)

Because Apple’s development environment builds on the frameworks of Cocoa and Cocoa Touch, what you have to write is the code that is specific to your own app. All the basic functionality is provided by Cocoa and the frameworks; you do not have to write any code to manage menus, for example (in most cases), and you don’t have to worry about implementing complex view structures on iOS such as navigation bars and split views. The code that you write is very specific code that fits into the existing frameworks. It might be code that overrides or extends an existing method, or it might be new methods that are unique to your own app.

### Who Should Read This Book

Even though the code that you write might not be extensive, you do have to understand the syntax and structure of Objective-C in order to write it and to understand the code that Apple provides for you.

You should have some basic experience with programming in order to read this book, but it is designed to bring you up to speed on the major prerequisites to understanding Objective-C, including the concepts of object-oriented programming. The book assumes that you have at least a basic understanding of the C programming language on which Objective-C is based. Don’t worry if you are far from a C expert; the concepts used in Objective-C are the basics.

### What This Book Covers

Objective-C has been the language of choice for the Cocoa environments and, before them, the NeXTSTEP and Rhapsody environments. Theoretically, it can be used in other contexts, but in practice, it is the language of these environments. Sometimes, drawing the line between Objective-C syntax and elements of the Cocoa environments and frameworks can be very difficult. This book focuses on the language itself. It provides a number of examples from code in the Cocoa frameworks as well as code in the examples from developer.apple.com and the templates built in to Xcode, but the primary focus is on the language. The book includes information on how to use the Xcode development tool because, for all intents and purposes, you have to use it to write Objective-C code.

## Downloading the Sample Files

You can download examples from the author's website at northcountryconsulting.com or from the publisher's site at informit.com/title/9780672334498.

## How This Book Is Organized

There are five parts to this book. You can focus on whichever one addresses an immediate problem, or you can get a good overview by reading straight through. As with all of the Sams Teach Yourself books, as much as possible each hour is made to stand on its own so that you can jump around to learn in your own way. Cross-references throughout the book help you find related material.

## Part I: Getting Started with Objective-C

This part gives you the high-level view of Objective-C.

- Hour 1, “Overview of the Developer Program”—Here you see how to register to become an Apple developer and gain access to the resources on developer.apple.com. You can choose from various options, but you must register before you can do any meaningful development work.

- Hour 2, “Object-Oriented Programming with Objective-C”—This hour shows you how Objective-C builds on top of C. It also covers how Objective-C implements object-oriented concepts and manages inheritance.

- Hour 3, “Using Object-Oriented Features in Objective-C”—Objective-C is a dynamic language that relies on messaging. Those concepts are explained here so that you can begin to implement your own apps.

- Hour 4, “Using Xcode 5”—This is the integrated development environment (IDE) you use to develop apps. You’ll see how to work with new features that make your coding faster and catches errors even before you build your app. Xcode integrates the Git source code repository so that you can easily track your code on your own Mac, a networked Mac, or a public repository such as GitHub.

- Hour 5, “Using Compiler Directives”—Compiler directives help you manage files and use the preprocessor to prepare code for the compiler itself.

## Part II: Working with the Objective-C Basics

This part of the book delves into the concepts of messaging, classes, selectors, building blocks, and memory.

- Hour 6, “Exploring Messaging and a Testbed App”—Messaging is the heart of Objective-C. You send messages rather than call methods or functions, and the difference between Objective-C and other languages is significant.

- Hour 7, “Declaring a Class in an Interface File”—This hour explores the basics of declaring a class. You see how to import other files and use forward declarations for classes and protocols.

- Hour 8, “Declaring Instance Variables in an Interface File”—You can assign instance variables to classes. You also see how to deal with static typing and the scope of instance variables.

- Hour 9, “Declaring Properties in an Interface File”—Objective-C lets you declare properties of a class in your interface file rather than declaring variables. The property declaration provides more features than a simple C variable declaration. Furthermore, the compiler can synthesize the accessors for the property based on the property declaration.

- Hour 10, “Declaring Methods in an Interface File”—Method declarations in Objective-C provide the same functionality that they do in other languages, but the details in this message-based environment are different.

- Hour 11, “Declaring Actions in an Interface File”—Actions are typically triggered by user actions in the interface. You declare them in your interface files and manage their interactions with Interface Builder.

- Hour 12, “Routing Messages with Selectors”—The target-action pattern is the basis for message routing; it is explained in this hour. You also see how to use selectors and the SEL data type.

- Hour 13, “Building on the Foundation”—Throughout Objective-C, you find certain patterns repeated over and over. These include its data types and the concept of mutable and immutable versions of them.

- Hour 14, “Defining a Class in an Implementation File”—After all those declarations, you get down to actually defining the code behind the declarations in this hour.

- Hour 15, “Organizing Data with Collections”—Arrays are one of the core features of programming languages. Objective-C adds additional collection objects, including dictionaries and sets. This hour covers how to use them.
