
today. The opportunity is there—the number of jobs for skilled Qt engineers is increasing every year.

This text is not only for those new to C++ and Qt. Experienced software developers can also obtain much value from the many surprising new ideas contained in Paul and Alan's work. The book also serves as a good lookup resource due to the large index.

Today Qt development takes place in the open with both Qt's own engineers and the large community of contributors working on the same code repository. We hope one day you will contribute code to Qt or add to the Qt ecosystem in another way as Paul and Alan have done with this excellent new book.

—Lars Knoll

Director of Qt Research and Development

This page intentionally left blank

## Preface

C++ had been in use for many years before it was standardized in 1989, which makes it a relatively mature language compared to others in popular use today. It is an important language for building fast, efficient, mission-critical systems. C++ is also one of the most flexible languages around, giving developers many choices of programming styles for uses ranging from high-level GUI code to low-level device drivers.

For a few years in the early 90s, C++ was the most popular object-oriented (OO) language in use, and many computer science (CS) students were introduced to object-oriented programming (OOP) via C++. This was because C++ provided a relatively easy transition to OOP for C programmers, and many CS professors had been teaching C previously.

Starting around 1996, Java gained favor over C++ as the first OO language for students to learn. There are a number of reasons that Java gained so much popularity.

- The language itself is simpler than C++.
- The language has built-in garbage collection, so programmers do not need to concern themselves with memory deallocation.
- A standard set of GUI classes is included in the development kit.
- The built-in String class supports Unicode.
- Multithreading is built into the language.
- It is easier to build and "plug in" Java Archives (JARs) than it is to recompile and relink libraries.
- Many Web servers provide Java application programming interfaces (APIs) for easy integration.
- Java programs are platform independent (Wintel, Solaris, MacOS, Linux, 'nix, etc.).

Many of these benefits can be achieved with C++ used with Qt.

- Qt provides a comprehensive set of GUI classes that run faster, look better, and are more flexible than Java's Swing classes.
- Signals and slots are easier to use than `(Action|Event|Key)Listener` interfaces in Java.
- Qt has a plugin architecture that makes it possible to load code into an application without recompiling or relinking.
- Qt provides `foreach`, which makes iteration through collections simpler to read and write.

Although Qt does not provide garbage collection, it provides a variety of alternatives you can use to avoid the need to delete heap objects directly:

- Containers (see Section 6.8) that support reference counting and copy on write
- Parents and children (see Section 8.2)
- QPointer, and QSharedPointer, and QWeakReference (see Section 19.11).
- Subobjects (see Section 2.14)
- Stack objects (see Section 20.3)

Using C++ with Qt comes close to (and sometimes exceeds) Java in ease of use, comprehensiveness, and convenience. It significantly exceeds Java in the areas of speed and efficiency, making everything from processing-intensive server applications to high-speed graphics-intensive games possible.

Another benefit of learning C++ with Qt comes from Qt's widespread use in open source projects. There is already a great wealth of free open source code that you can learn from, reuse, and perhaps help to improve.

## How to Use This Book

Part I contains the meat of the course: introduction to C++, UML, Qt core, QObjects, Widgets, Model-View, SQL, XML, and design patterns. This Part is designed to avoid forward referencing as much as possible, and it presents the topics in an order and a level of detail that should not overwhelm someone who is new to C/C++.

For completeness and for reference, Part II covers in more depth some of the "dry" but important C++ features that were introduced in Part I. By the time you have reached this point, these ideas should be a lot easier to understand.

At the end of each chapter, you will find exercises and review questions. Most of the programming exercises have solutions available to instructors on our Web site. For the questions, if the answers are not in the preceding chapter, then often there are pointers on where to find them. If this book is used for a course, these questions could be asked by the student or by the teacher, in the classroom or on an exam.

## A Note About Formats

What you are reading now is only one of a number of possible versions available. Because the document was originally written in XML, using a "literal programming" style, we can generate a variety of different versions (bulleted slides, paragraphed textbook, with or without solutions, etc.) in a variety of different formats (HTML, pdf, ps, htmlhelp).

Each programming example is extracted from working source code. The Web version provides a hyperlink from each code excerpt to its full source file. This makes it easy to try the examples yourself. The text and listings in the Web version also contain hyperlinks from each library ClassName to its class documentation page.

## Preface to the Second Edition

It is hard to know when a book is "finished," especially when writing about a subject (Qt) that is also under constant development. So, like Qt, our book has been under constant development since its conception.

Since the publication of the first edition, Trolltech released Qt 4.2, Nokia purchased Trolltech, Nokia released Qt 4.7.3, and Alan became a Nokia Certified Qt Specialist.

In the second edition, there are improvements in every chapter. Many eyeballs have scrutinized it, and we have rewritten a number of examples and explanations. We have added new exercises and review questions, some with handouts and solutions.

The first part of the book has been rearranged to introduce Qt earlier than before. We decided to take advantage of some of Qt’s static convenience functions to write simple dialog-based applications prior to fully covering classes, functions, etc. File Streams have also been introduced earlier so that we could present more interesting examples and assignments.

Widgets, Main Windows, Models and Views, Reflection, Threads, and Databases have all been rewritten to use new classes that have been added to Qt since our first edition went to press. The Models and Views chapter has been revised and now explains the use of Delegates, QXmlStreamReader, QStandardItemModel, QFileSystemModel, QColumnView, sorting and filtering, cut and paste, and drag and drop.

The section on threads has been completely rewritten to highlight the advantages of using QtConcurrent algorithms rather than managing the QThreads directly from your code.

The Dynamic Forms chapter is gone. Instead, we show how to design forms manually and with the assistance of QtCreator/Designer, pointing out various techniques of integrating designer forms with user code.

The media player examples and exercises have been rewritten to use Phonon. The FileVisitor example, which was originally developed back in the Qt3 days, has outlived its usefulness now that we have QDirIterator. The section on Iteration is new, and there is no longer a section devoted to the rarely used Visitor pattern. Instead, we emphasize the Iterator pattern.

Some classes we placed in our libraries have been simplified or adapted to use the capabilities of the newest Qt components. We show new smart and shared pointers and how to use them.

More design patterns have been introduced and described. For each pattern, we have either provided an implementation (perhaps as an exercise) or, where appropriate, we have pointed out the Qt classes that implement or use the pattern.

Tips and best practices have been taken from various sources, including Nokia's official Qt training material, and are made available to you here. All of the examples in this edition have been tested with Qt 4.7.

1 Make sure that the libphonon-dev package has been installed if you plan to work with those materials.
