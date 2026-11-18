
- Further Reading . . . . . . . . . . . . . . . . . . . . . . . . 335

## SVG . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 335

- Drawing in SVG . . . . . . . . . . . . . . . . . . . . . . . . 336
- SVG Filters . . . . . . . . . . . . . . . . . . . . . . . . . . 339
- Using the Raphaël Library . . . . . . . . . . . . . . . . . . 340
- Canvas versus SVG . . . . . . . . . . . . . . . . . . . . . . 343

## Drag and Drop . . . . . . . . . . . . . . . . . . . . . . . . . 344

- Feeding the WAI-ARIA Cat . . . . . . . . . . . . . . . . . . 345
- Making Elements Draggable . . . . . . . . . . . . . . . . . . 346
- The DataTransfer Object . . . . . . . . . . . . . . . . . . . 347
- Accepting Dropped Elements . . . . . . . . . . . . . . . . . 348
- Further Reading . . . . . . . . . . . . . . . . . . . . . . . . 351
- That's All, Folks! . . . . . . . . . . . . . . . . . . . . . . . 351

## Appendix A Modernizr . . . . . . . . . . . . . . . . . . . . . 353

- Using Modernizr with CSS . . . . . . . . . . . . . . . . . . 354
- Using Modernizr with JavaScript . . . . . . . . . . . . . . . 356
- Further Reading . . . . . . . . . . . . . . . . . . . . . . . . 357

## Appendix B WAI-ARIA . . . . . . . . . . . . . . . . . . . . . 359

- How WAI-ARIA Complements Semantics . . . . . . . . . . . . 359
- The Current State of WAI-ARIA . . . . . . . . . . . . . . . . 360
- Further Reading . . . . . . . . . . . . . . . . . . . . . . . . 361

## Appendix C Microdata . . . . . . . . . . . . . . . . . . . . . 363

- Aren't HTML5's semantics enough? . . . . . . . . . . . . . . 364
- The Microdata Syntax . . . . . . . . . . . . . . . . . . . . . 365
- Understanding Name-Value Pairs . . . . . . . . . . . . . . . . 365
- Microdata Namespaces . . . . . . . . . . . . . . . . . . . . . 366
- Further Reading ........................ 367

## Preface

Welcome to _HTML5 & CSS3 for the Real World_. We're glad you've decided to join us on this journey of discovering some of the latest and the greatest in front-end website building technology.

If you've picked up a copy of this book, it's likely that you've dabbled to some degree in HTML and CSS. You might even be a bit of a seasoned pro in certain areas of markup, styling, or scripting, and now want to extend those skills further by dipping into the features and technologies associated with HTML5 and CSS3.

Learning a new task can be difficult. You may have limited time to invest in poring over the official documentation and specifications for these web-based languages. You also might be turned off by some of the overly technical books that work well as references but provide little in the way of real-world, practical examples.

To that end, our goal with this book is to help you learn through hands-on, practical instruction that will assist you to tackle the real-world problems you face in building websites today—with a specific focus on HTML5 and CSS3.

But this is more than just a step-by-step tutorial. Along the way, we'll provide plenty of theory and technical information to help fill in any gaps in your understanding—the whys and hows of these new technologies—while doing our best not to overwhelm you with the sheer volume of cool new stuff. So let's get started!

## Who Should Read This Book

This book is aimed at web designers and front-end developers who want to learn about the latest generation of browser-based technologies. You should already have at least intermediate knowledge of HTML and CSS, as we won't be spending any time covering the basics of markup and styles. Instead, we'll focus on teaching you what new powers are available to you in the form of HTML5 and CSS3.

The final two chapters of this book cover some of the new JavaScript APIs that have come to be associated with HTML5. These chapters, of course, require some basic familiarity with JavaScript—but they're not critical to the rest of the book. If you're unfamiliar with JavaScript, there's no harm in skipping over them for now, returning later when you're better acquainted with it.

## Conventions Used

You'll notice that we've used certain typographic and layout styles throughout the book to signify different types of information. Look out for the following items:

## Code Samples

Code in this book will be displayed using a fixed-width font, like so:

```
<h1>A Perfect Summer's Day</h1>
<p>It was a lovely day for a walk in the park. The birds were singing and the kids were all back at school.</p>
```

If the code is to be found in the book's code archive, the name of the file will appear at the top of the program listing, like this:

```
.footer {
background-color: #CCC;
border-top: 1px solid #333;
}
```

If only part of the file is displayed, this is indicated by the word excerpt:

```
border-top: 1px solid #333;
```

If additional code is to be inserted into an existing example, the new code will be displayed in bold:

```
function animate() {
new_variable = "Hello";
}
```

Where existing code is required for context, rather than repeat all the code, a vertical ellipsis will be displayed:

```
function animate() {
  ...
  return new_variable;
}
```

Some lines of code are intended to be entered on one line, but we've had to wrap them because of page constraints. A ➞ indicates a line break that exists for formatting purposes only, and should be ignored:

```
URL.open("http://www.sitepoint.com/blogs/2015/05/28/user-style-she
➞ets-come-of-age/");
```

## Tips, Notes, and Warnings

- **Hey, You!**
  Tips will give you helpful little pointers.

- **Ahem, Excuse Me ...**
  Notes are useful asides that are related—but not critical—to the topic at hand. Think of them as extra tidbits of information.

- **Make Sure You Always ...**
  ... pay attention to these important points.

- **Watch Out!**
  Warnings will highlight any gotchas that are likely to trip you up along the way.

## Supplementary Materials

http://www.learnable.com/books/htmlcss2/

The book's website, which contains links, updates, resources, and more.

https://github.com/spbooks/htmlcss2/
The downloadable code archive for this book.

http://community.sitepoint.com/
SitePoint's forums, for help on any tricky web problems.

books@sitepoint.com
Our email address, should you need to contact us for support, to report a problem, or for any other reason.

## Acknowledgments

We'd like to offer special thanks to the following members of the SitePoint and Learnable community who made valuable contributions to this edition of the book:

Martin Ansdell-Smith, Ilya Bodrov, Jacob Christiansen, Ethan Glass, Gerard Konars, Dityo Nurasto, Thom Parkin, Guilherme Pereira, Jason Rogers, Bernard Savonet, and Julian Tancredi.

## Alexis Goldstein

Thank you to Simon Mackie and Aurelio DeRosa. Simon, you always kept us on track and helped to successfully wrangle three co-authors, no small feat. And Aurelio, your incredible attention to detail, impressive technical expertise and catching of errors has made this book so much better than it would have been without your immense contributions. Thank you to my co-authors, Louis and Estelle, who never failed to impress me with their deep knowledge, vast experience, and uncanny ability to find bugs in the latest browsers. A special thank you to Estelle for the encouragement, for which I am deeply grateful.

## Louis Lazaris

Thank you to my wife for putting up with my odd work hours while I took part in this great project. Thanks to my talented co-authors, Estelle and Alexis, for gracing me with the privilege of having my name alongside theirs, and, of course, to our expert reviewer Aurelio De Rosa for always challenging me with his great technical insight. And special thanks to the talented staff at SitePoint for their super-professional handling of this project and everything that goes along with such an endeavor.

## Estelle Weyl

Thank you to the entire open source community. With the option to “view source,” I have learned from every developer who opted for markup rather than plugins. I would especially like to thank Jen Mei Wu and Sandi Watkins, who helped point me in the right direction when I began my career. And thank you to my developer friends at Opera, Mozilla, and Google for creating awesome browsers and even better developer tools, providing us with the opportunity to not just play with HTML5 and CSS3, but also to write this book.

## Want to Take Your Learning Further?

Thanks for buying this book—we appreciate your support. Do you want to continue learning? You can now gain unlimited access to courses and ALL SitePoint books at Learnable for one low price. Enroll now and start learning today! Join Learnable and you’ll stay ahead of the newest technology trends: http://www.learnable.com.
