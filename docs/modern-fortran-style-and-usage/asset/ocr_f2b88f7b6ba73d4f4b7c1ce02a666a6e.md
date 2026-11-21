# Preface

# Audience

We wrote this book for anyone who writes programs using Fortran. We think it will be useful for the following categories of programmers:

+   - Those who are learning Fortran from scratch and want to start on the right foot.
+   - Those who are familiar with pre-modern FORTRAN (up to FORTRAN 77) and would like to learn some of the new concepts and techniques of modern Fortran (Fortran 90 to Fortran 2008).
+   - Those who have advanced knowledge of Fortran, have experimented with various styles, and are open to new ways to improve their programs.
+   - Those who have experience with other languages, who know the importance of good coding style and who want to apply it to their Fortran code.
+   - Those who want to create coding guidelines for teams of programmers, or establish a good style for a project.

# General Considerations

The past four revisions of the Fortran Standard comprise alternating major and minor revisions, Fortran 90 and Fortran 2003 being the former, Fortran 95 and Fortran 2008 the latter. This book concentrates primarily on Fortran 2003. We present Fortran 90/95 methods and note where the techniques and methods of Fortran 2003 supercede them. Fortran 2008 capabilities are described, but to a lesser extent.

Each programmer will judge the importance of the new features of the language based on his or her experience and needs. The new C Interoperability may be very important to a programmer who often needs to build an application written in both languages. To another, the new object orientation may be more important, and for a third, the new parallel programming features in Fortran 2008 will be of great value.

This book is not a textbook, nor is it an exhaustive guide to the language. For those needs, in addition to the standard itself, we refer the reader to References [55] and [1], both with long publishing histories. This book is, instead, a book of guidelines, or rules, that a reader may want to adopt when writing code. We attempt to explain what we consider to be good coding techniques. Some of these are general – they apply to all languages – others are specific to Fortran. We