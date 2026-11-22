
## 12 Forms and Validation 339

- Plug-in 90: FieldPrompt() 340
- About the Plug-in 340
- Variables, Arrays, and Functions 341
- How It Works 341
- How To Use It 342
- The Plug-in 342
- Plug-in 91: ResizeTextarea() 343
- About the Plug-in 343
- Variables, Arrays, and Functions 344
- How It Works 345
- How To Use It 346
- The Plug-in 346
- Plug-in 92: ValidateEmail() 346
- About the Plug-in 347
- Variables, Arrays, and Functions 347
- How It Works 347
- How To Use It 348
- The Plug-in 348
- Plug-in 93: ValidatePassword() 349
- About the Plug-in 349
- Variables, Arrays, and Functions 350
- How It Works 350
- How To Use It 350
- The Plug-in 351
- Plug-in 94: CleanupString() 351
- About the Plug-in 352
- Variables, Arrays, and Functions 352
- How It Works 352
- How To Use It 353
- The Plug-in 353
- Plug-in 95: ValidateCreditCard() 353
- About the Plug-in 354
- Variables, Arrays, and Functions 354
- How It Works 354
- How To Use It 356
- The Plug-in 356

## 13 Solutions to Common Problems 359

- Plug-in 96: RollingCopyright() 360
- About the Plug-in 360
- Variables, Arrays, and Functions 360
- How It Works 360
- How To Use It 361
- The Plug-in 361
- Plug-in 97: Alert() 361
- About the Plug-in 362
- Variables, Arrays, and Functions 363
- How It Works 363
- How To Use It 365
- The Plug-in 366
- Plug-in 98: ReplaceAlert() 367
- About the Plug-in 367
- Variables, Arrays, and Functions 368
- How It Works 368
- How To Use It 368
- The Plug-in 368
- Plug-in 99: ToolTip() 368
- About the Plug-in 368
- Variables, Arrays, and Functions 369
- How It Works 370
- How To Use It 372
- The Plug-in 372
- Plug-in 100: CursorTrail() 373
- About the Plug-in 374
- Variables, Arrays, and Functions 374
- How It Works 375
- How To Use It 377
- The Plug-in 378
- Plug-in 101: TouchEnable() 379
- About the Plug-in 379
- Variables, Arrays, and Functions 380
- How It Works 380
- How To Use It 382
- The Plug-in 383

## Index 385

This page intentionally left blank

## Acknowledgments

I would like to thank Wendy Rinaldi for giving me the opportunity of putting together another book of handy plug-ins. I also want to thank loya, Alan, Melinda, Tania, and everyone else who has helped create this book, without whom it would not be the same. McGraw-Hill is an exceptionally professional and friendly company to work with, and it has once again been a pleasure.

This page intentionally left blank

## Introduction

JavaScript is the free language built into all modern browsers including Internet Explorer, Firefox, Safari, Opera, and Chrome. It is the power behind dynamic HTML and the Ajax environment used for Web 2.0 websites such as Facebook, Flickr, Gmail, and many others. *Plug-in JavaScript* is aimed squarely at people who have learned basic HTML (and perhaps a little CSS and JavaScript) and are interested in doing more. For example, you may wish to create more dynamic menu systems, provide mouse hover effects, or support Ajax functionality. In this book you will be shown how to do all these things and much more using very simple JavaScript, and it is never assumed that you know anything about a solution. Instead, you are taken through each example step by step with the explanations included, so there is no need to look up anything elsewhere; every solution is complete and applicable immediately.

Where possible, the book purposefully ignores more advanced JavaScript techniques such as object-oriented programming (even though they may sometimes be more powerful) to make it easy for you to understand all the plug-ins. Not using these advanced techniques doesn't mean the plug-ins are any less useful; rather, they may simply take a few extra lines of code to achieve the same result, which will generally run just as fast as more compact code.

The book can be dipped into as required because each chapter is self-contained—when you have a particular problem to solve, you can refer to the relevant chapter and it will be all that you need.

## About JavaScript

The JavaScript programming language is already over 15 years old and is more popular than ever. Written by Brendan Eich at Netscape and previously known by the names Mocha and LiveScript, JavaScript was first incorporated into the Netscape Navigator browser in 1995, the same time that Netscape added support for Sun's Java technology.

JavaScript is a quite different language from Java, but as part of a marketing deal made between Netscape and Sun Microsystems, it was given its name to benefit from the general buzz surrounding the Java language. To justify this naming, all Java keywords are reserved in JavaScript, its standard library follows Java's naming conventions, and its Math and Date objects are based on Java 1 classes. Also, the trademark name “JavaScript” now belongs to Oracle Corporation—but the similarities end there.
