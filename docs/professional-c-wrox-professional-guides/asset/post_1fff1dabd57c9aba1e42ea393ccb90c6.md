
- How to use the C++11 static asserts
- The symptoms that a bug exhibits may appear to be unrelated to the actual cause.
- Object diagrams can be helpful in debugging, especially during an interview.

## Types of Questions

During an interview, you might be challenged with an obscure debugging problem. Remember that the process is the most important thing, and the interviewer probably knows what. Even if you don't find the bug during the interview, make sure that the interviewer knows what steps you would go through to track it down. If the interviewer hands you a function and tells you that it crashes during execution, he or she should award just as many points to a candidate who properly discusses the sequence of steps to find the bug, as to a candidate who finds it right away.

## CHAPTER 28: INCORPORATING DESIGN TECHNIQUES AND FRAMEWORKS

Each of the techniques presented in Chapter 28 makes a fine interview question. Rather than repeat what you already read in the chapter, we suggest that you skim back over Chapter 28 prior to an interview to make sure that you are able to understand each of the techniques.

If you are being interviewed for a GUI-based job, you should know about the existence of frameworks such as MFC, Qt, and possibly others.

## CHAPTER 29: APPLYING DESIGN PATTERNS

Because design patterns are very popular in the professional world (many candidates even list them as skills), it's likely that you'll encounter an interviewer who wants you to explain a pattern, give a use case for a pattern, or implement a pattern.

## Things to Remember

- The basic idea of a pattern as a reusable object-oriented design concept
- The patterns you have read about in this book, as well as others that you've used in your work
- There are hundreds of patterns with often-conflicting names, so you and your interviewer may use different words for the same pattern.

## Types of Questions

Answering questions about design patterns is usually a walk in the park, unless the interviewer expects you to know the details of every single pattern known to humankind. Luckily, most interviewers who appreciate design patterns will just want to chat with you about them and get your opinions. After all, looking up concepts in a book or online instead of memorizing them is a good pattern itself.

## Annotated Bibliography

This appendix contains a list of books and online resources on various C++-related topics that were either consulted while writing this book, or are recommended for further or background reading.

## C++

## Beginning C++

- Harvey M. Deitel and Paul J. Deitel, C++ How to Program (Seventh Edition), Prentice Hall, 2009, ISBN: 0-136-11726-0.
  - Known as the “Deitel” book, this text assumes no prior programming experience.
- Bruce Eckel, Thinking in C++, Volume 1: Introduction to Standard C++ (Second Edition), Prentice Hall, 2000, ISBN: 0-139-79809-9.
  - An excellent introduction to C++ programming that expects the reader to know C already. Available at no cost online at www.bruceeckel.com.
- Stanley B. Lippman, Josée Lajoie, and Barbara E. Moo, C++ Primer (Fourth Edition), Addison-Wesley, 2005, ISBN: 0-201-72148-1.
  - Requires no knowledge of C++, but assumes experience with high-level object-oriented languages.
- Steve Oualline, Practical C++ Programming (Second Edition), O’Reilly, 2003, ISBN: 0-596-00419-2.
  - An introductory C++ text that assumes no prior programming experience.
- Walter Savitch, Problem Solving with C++ (Eighth Edition), Addison-Wesley, 2011, ISBN: 0-132-16273-3.
  - This book assumes no prior programming experience. It is often used as a textbook in introductory programming courses.

## General C++

- Marshall Cline, C++ FAQ LITE, www.parashift.com/c++-faq-lite.
- Marshall Cline, Greg Lomow, and Mike Girou, C++ FAQs (Second Edition), Addison-Wesley, 1998, ISBN: 0-201-30983-1.
  - This compilation of frequently asked questions from the comp.lang.c++ newsgroup is useful for quickly looking up a specific point about C++. The printed version contains more information than the online version, but the material available online should be sufficient for most professional C++ programmers.
- Stephen C. Dewhurst, C++ Gotchas, Addison-Wesley, 2002, ISBN: 0-321-12518-5.
  - Provides 99 specific tips for C++ programming.
- Bruce Eckel and Chuck Allison, Thinking in C++, Volume 2: Practical Programming, Prentice Hall, 2003, ISBN: 0-130-35313-2.
  - The second volume of Eckel's book covers more advanced C++ topics. It's also available at no cost online at www.bruceeckel.com.
- Ray Lischner, C++ in a Nutshell, O'Reilly, 2003, ISBN: 0-596-00298-X.
  - A C++ reference covering everything from the basics to more-advanced material.
- Scott Meyers, Effective C++ (Third Edition): 55 Specific Ways to Improve Your Programs and Designs, Addison-Wesley, 2005, ISBN: 0-321-33487-6.
- Scott Meyers, More Effective C++: 35 New Ways to Improve Your Programs and Designs, Addison-Wesley, 1996, ISBN: 0-201-63371-X.
  - These two books provide excellent tips and tricks on commonly misused and misunderstood features of C++.
- Stephen Prata, C++ Primer Plus (Fifth Edition), Sams Publishing, 2004, ISBN: 0-672-32697-4.
  - One of the most comprehensive C++ books available.
- Bjarne Stroustrup, The C++ Programming Language (Special Third Edition), Addison-Wesley, 2000, ISBN: 0-201-70073-5.
  - The "Bible" of C++ books, written by the designer of C++ himself. Every C++ programmer should own a copy of this book, but it can be a bit obscure in places for the C++ novice.
- British Standards Institute, The C++ Standard: Incorporating Technical Corrigendum No. 1, Wiley, 2003, ISBN: 0-470-84674-7.
  - This book is almost 800 pages of dense standardese. It doesn't explain how to use C++, only what the formal rules are. We don't recommend this book unless you really want to understand every detail of C++.
- Newsgroups at http://groups.google.com, including comp.lang.c++.moderated and comp.std.c++.
  - The newsgroups contain a lot of useful information if you're willing to wade through the flame wars, insults, and misinformation that appear as well.
- The C++ Resources Network at www.cplusplus.com. This site contains a lot of information related to C++.

### I/O Streams and Strings

- Cameron Hughes and Tracey Hughes, Mastering the Standard C++ Classes: An Essential Reference, Wiley, 1999, ISBN: 0-471-32893-6.
  - A good book for learning how to write custom istream and ostream classes.
- Cameron Hughes and Tracey Hughes, Stream Manipulators and Iterators in C++, www.informit.com/articles/article.aspx?p=71014.
  - This well-written article by the authors of Mastering the Standard C++ Classes takes the mystery out of defining custom stream manipulators in C++.
- Philip Romanik and Amy Muntz, Applied C++: Practical Techniques for Building Better Software, Addison-Wesley, 2003, ISBN: 0-321-10894-9.
  - In addition to a unique blend of software development advice and C++ specifics, this book provides one of the best explanations we've read of locale and Unicode support in C++.
- Joel Spolsky, The Absolute Minimum Every Software Developer Absolutely, Positively Must Know About Unicode and Character Sets (No Excuses!), www.joelonsoftware.com/articles/Unicode.html.
  - After reading Joel's treatise on the importance of localization, you'll want to check out his other entries on Joel on Software.
- The Unicode Consortium, The Unicode Standard 5.0, Addison-Wesley, 2006, ISBN: 0-321-48091-0.
  - This is the definitive book on Unicode, which all developers using Unicode must have.
- Unicode, Inc., Where is my Character?, www.unicode.org/standard/where.
  - The best resource for finding Unicode characters, charts, and tables.
- Wikipedia Universal Character Set, http://en.wikipedia.org/wiki/Universal_Character_Set.
  - An explanation of what the Universal Character Set (UCS) is, including the Unicode standard.

### The C++ Standard Library

- Nicolai M. Josuttis, The C++ Standard Library: A Tutorial and Reference, Addison-Wesley, 1999, ISBN: 0-201-37926-0.
  - This book covers the entire standard library, including I/O streams and strings as well as the containers and algorithms. It's an excellent reference.
