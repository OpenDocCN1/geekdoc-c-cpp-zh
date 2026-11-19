
This page intentionally left blank

## Acknowledgments

Thanks to the many authors and contributors involved in the following open source projects, for making the free tools, for answering questions, and for writing good docs. We reused each of these programs to make this book:

- jEdit¹
- Umbrello²
- Firefox³
- Doxygen⁴
- dia⁵
- imagemagick⁶
- graphviz⁷
- KDE, amarok, taglib⁸
- docbook, ¹¹ docbook-xsl¹²
- xsltproc, xmllint, gnu xml libs¹³

- ¹ http://jedit.sourceforge.net
- ² http://uml.sourceforge.net/index.php
- ³ http://www.mozilla.org/products/firefox/
- ⁴ http://www.stack.nl/~dimitri/doxygen/
- ⁵ http://www.gnome.org/projects/dia/
- ⁶ http://www.imagemagick.org/script/index.php
- ⁷ http://www.research.att.com/sw/tools/graphviz/
- ⁸ http://www.kde.org/
- ⁹ http://amarok.kde.org/
- ¹⁰ http://developer.kde.org/~wheeler/taglib.html
- ¹¹ http://www.docbook.org/
- ¹² http://docbook.sourceforge.net/projects/xsl/
- ¹³ http://xmlsoft.org/XSLT/xsltproc2.html

- subversion¹⁴ git¹⁵
- MoinMoin¹⁶
- Bugzilla¹⁷
- Apache httpd, ¹⁸ ant, ¹⁹ fop²⁰
- pidgin²¹
- Python²²
- ReportLab PyRXP²³
- QtCreator²⁴
- mysql²⁵
- GNU Emacs²⁶
- Linux, ²⁷ gcc, ²⁸ gdb²⁹
- valgrind³⁰

- ¹⁴ http://subversion.tigris.org/
- ¹⁵ http://git-scm.com/
- ¹⁶ http://moinmoin.wikiwikiweb.de/
- ¹⁷ http://www.bugzilla.org/
- ¹⁸ http://httpd.apache.org/
- ¹⁹ http://ant.apache.org/
- ²⁰ http://xmlgraphics.apache.org/fop/
- ²¹ http://www.pidgin.im/
- ²² http://www.python.org/
- ²³ http://www.reportlab.org/pyRXP.html
- ²⁴ http://qt.nokia.com/products/developer-tools/
- ²⁵ http://www.mysql.com/
- ²⁶ http://www.gnu.org/software/emacs/emacs.html
- ²⁷ http://www.kernel.org/
- ²⁸ http://gcc.gnu.org/
- ²⁹ http://www.gnu.org/software/gdb/gdb.html
- ³⁰ http://valgrind.org/

Thanks to Norman Walsh [docbook] and Bob Stayton [docbookxsl] for developing and documenting a superb system of publishing tools. Thanks to the rest of the docbook community for help and guidance.

Thanks to the volunteers @debian.org for keeping testing up to date and still stable enough to be a productive development platform. Thanks to irc.freenode.net for bringing together a lot of good brains.

Thanks to Emily Ezust for wordsmithing skills and for getting us started with Qt in the first place. Thanks to the reviewers who provided input and valuable feedback on the text: Johan Thelin, Stephen Dewhurst, Hal Fulton, David Boddie, Andy Shaw, and Jasmin Blanchette. Thanks to Matthias Ettrich for the vision and motivation. Thanks to the Trolls@Nokia for writing good docs, producing QtCreator, answering questions on the mailing lists, and porting Qt over to mobile devices.

Thanks to the editorial and production staff at Prentice Hall for their meticulous reading of our book and for helping us to find the errors that were distributed throughout the text.

Thanks to Chris Craig, Chris Gaal, and the other gurus at ics.com for feedback and technical assistance. Thanks to ics.com for bringing together a team of Qt experts who are a pleasure to work with.

Finally, thanks to Suffolk University, a source of great support throughout this project. Thanks also to the students who took CMPSC 331/608 using the evolving versions of this book since fall 2003 and to our colleagues at many universities who used various forms of our book for their classes and who provided us with a stream of valuable bug reports and feedback.

## Rationale for the Book

At Suffolk University, we buck the popular trend and continue teaching object-oriented programming using C++. For many years we taught a standard one-semester OOP/C++ course that had the CS1-CS2 sequence as prerequisite and a data structures and algorithms course as requisite. Our CS1-CS2 sequence was based on the C programming language for many years and is now taught in Java. In the OOP course, students developed substantial mastery of the core C++ language, the Standard Template Library (STL), and an understanding of key OO concepts such as encapsulation, refactoring, and tool development. However, we found that STL is a library that often overwhelms students and causes them to spend too much time on low-level programming constructs and template issues. In addition, the naming conventions used do not encourage the kind of programming style we prefer.

Furthermore, STL does not provide a basis for writing applications with GUIs, so another framework would have to be used anyway.

During the summer of 2003, while Qt 3.2 was the current version, we decided to develop a book that would approach OOP/C++ at a higher level. We wanted to provide a substantial introduction to GUI programming using the multiplatform Qt framework and to introduce and use some important design patterns. When Qt 4.0 was released, we did some extensive rewriting to accommodate the code-breaking improvements that it introduced.

We designed this book first as a textbook to be used in a university class, but we did so in an extensive way and included lots of information that can make it useful for readers with a wide range of backgrounds: from those who already program in C or another procedural language and want to learn OO and GUI programming, to those who have no C background but are familiar with Basic, Java, Python, or another programming language and want to learn C++. The first part of the book is aimed at familiarizing all audiences with basic C++ elements, OO concepts, UML, and the core Qt classes.

We believe that readers understand ideas best when they apply them, and we found this to be especially true with design patterns. Many of the Qt classes or code examples are concrete implementations of some of the more popular design patterns described in [Gamma95]. For each design pattern that we discuss, we make available the source code for our example and include exercises that challenge readers to reuse, refine, and extend that code.

Reuse of libraries requires an understanding not only of libraries but of modular software, the linker, and library design. We have included substantial advice distilled from experience (ours and our students') and from online discussion communities. We found that this helped our students cope with most of the problems they encountered in courses based on early versions of this book.

We used evolving versions of this book in Suffolk University's OOP/C++ course each semester during the academic years 2003–2004 through 2010–2011, with increasingly promising results and with much valuable feedback from our students. In the earlier version of this course (prior to 2003), students typically would write thousands of lines of code for their programming projects. By contrast, with the emphasis now on code reuse and the exploitation of robust tool libraries, student programming projects have fewer lines of student code but are much more interesting and, we feel, provide a much more valuable learning experiences.

There are many C++ books in print that either teach C++ or teach Qt, but we found that the C++ books use a variety of different programming styles, and they emphasize some topics that we do not often use with Qt. All the Qt books we have seen assume prior C++ knowledge. This book, by contrast, assumes no C or C++ programming experience, and it covers the language features of C++ that you need to know to use Qt classes as early as possible in the examples and assignments. It can be used as a textbook for teaching C++ and design patterns, with an emphasis on code design and reuse.

As far as we know, there are no other university-level C++ textbooks that contain Qt examples and provide review questions, exercises, solutions, and lecture slides for instructors. Code examples, lab handouts, and other useful materials can be downloaded from our [dist] directory (the URL for which can be found in the "Bibliography" at the end of this book).
