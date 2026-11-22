
## A Review of Matrix Algebra 285
- A.1 Terminology and Notation 285
  - A.1.1 Matrix Addition and Multiplication 286
- A.2 Matrix Transpose 287
- A.3 Linear Independence 288
- A.4 Determinants 288
- A.5 Matrix Inverse 288
- A.6 Eigenvalues and Eigenvectors 289
- A.7 Matrix Algebra in R 290

## B R Quick Start 293
- B.1 Correspondences 293
- B.2 Starting R 294
- B.3 First Sample Programming Session 294
- B.4 Second Sample Programming Session 298
- B.5 Third Sample Programming Session 300
- B.6 The R List Type 301
  - B.6.1 The Basics 301
  - B.6.2 The Reduce() Function 302
  - B.6.3 S3 Classes 302
  - B.6.4 Handy Utilities 304
- B.7 Debugging in R 305

## C Introduction to C for R Programmers 307
- C.0.1 Sample Program 307
- C.0.2 Analysis 308
- C.1 C++ 310

## Index 311

## Preface

Thank you for your interest in this book. I've very much enjoyed writing it, and I hope it turns out to become very useful to you. To set the stage, there are a few general points of information I wish to present.

## Goals:

This book will hopefully live up to its title—Parallel Computing for Data Science. Unlike almost every other book I'm aware of on parallel computing, you will not find a single example here dealing with solving partial differential equations and other applications to physics. This book really is devoted to applications in data science—whether you define that term to be statistics, data mining, machine learning, pattern recognition, analytics, or whatever.1

This means more than simply that the book's examples involve applications chosen from the data science field. It also means that the data structures, algorithms and so on reflect this orientation. This will range from the classic "n observations, p variables" matrix format to time series to network graph models to various other structures common in data science.

While the book is chock full of examples, it aims to emphasize general principles. Accordingly, after presenting an introductory code example in Chapter 1 (general principles are meaningless without real examples to tie them to), I devote Chapter 2 not so much as how to write parallel code, as to explaining what the general factors are that can rob a parallel program of speed. This is a crucial chapter, referred to constantly in the succeeding chapters. Indeed, one can regard the entire book as addressing the plight of the poor guy described at the beginning of Chapter 2:

1 Ironically, I myself am not a big fan of the term data science, but it does encompass these various views, and highlight the point that this book is about data, not physics.

Here is an all-too-common scenario: An analyst acquires a brand new multicore machine, capable of wondrous things. With great excitement, he codes up his favorite large problem on the new machine—only to find that the parallel version runs more slowly than the serial one. What a disappointment! Let's see what factors can lead to such a situation...

The use of the word *computing* in the book's title reflects the fact that the book's main focus is indeed *computation*. This is in contrast to parallel data processing, such as in distributed file storage exemplified by that of Hadoop, though a chapter is devoted to such settings.

The main types of computing platforms covered are multicore, cluster and GPU. In addition, there is considerable coverage of Thrust, a wonderful tool that greatly eases the programming of multicore machines and GPUs—and simultaneously, in the sense that the same code is usable on either platform! I believe readers will find this material especially valuable.

One thing this book is not is a user manual. Though it uses specific tools throughout, such as R's **parallel** and **Rmpi** packages, OpenMP, CUDA and so on, this is for the sake of concreteness. The book will give the reader a solid introduction to these tools, but is not a compendium of all the different function arguments, environment options and so on. The intent is that the reader, upon completing this book, will be well-poised to learn more about these tools, and most importantly, to write effective parallel code in various other languages, be it Python, Julia or whatever.

## Necessary background:

If you consider yourself reasonably adept in using R, you should find most of this book quite accessible. A few sections do use C/C++, and prior background in those languages is needed if you wish to read those sections in full detail. However, even without knowing C/C++, well, you should still find that material fairly readable, and of considerable value. Appendices summarizing R for C programmers, and introducing C to R people, are included.

You should be familiar with basic math operations with matrices, mainly multiplication and addition. Occasionally some more advanced operations will be used, such as inversion (and its cousins, such as QR methods) and diagonalization, which are presented in Appendix A.

## Machines:

Except when stated otherwise, all timing examples in this book were run on a 16-core Ubuntu machine, with hyperthreading degree 2. I generally used 2 to 24 cores, a range that should be similar to the platforms most readers will have available. I anticipate that the typical reader will have access to a multicore system with 4 to 16 cores, or a cluster with dozens of nodes. But even if you only have a single dual-core machine, you should still find the material here to be valuable.

For those rare and lucky readers who have access to a system consisting of thousands of cores, the material still applies, subject to the book’s point that for such systems, the answer to the famous question, “Does it scale?” is often No.

## CRAN packages and code:

This book makes use of several of my packages on CRAN, the R contributed software repository (http://cran.r-project.org): Rdsm, partools and matpow.

Code for the examples in this book is available at the author’s Web page for the book, http://heather.cs.ucdavis.edu/pardatasci.html.

## A note on fonts:

Function and variable names are in bold face, as are R packages (but not other packages). Code listings use the lstlisting package for LaTeX, usually tailored to the language used, e.g. R or C. Math italic font is used for mathematical quantities.

## Thanks:

I wish to thank everyone who provided information useful to this project, either directly or indirectly. An alphabetic list would include Jill Allaire, Stuart Armbler, Matt Butner, Federico De Giuli, Matt Dowle, Dirk Eddelbuettel, David Giles, Stuart Hansen, Richard Heiberger, Bill Hsu, Michael Kane, Sameer Khan, Bryan Lewis, Mikel McDaniel, Richard Minner, George Ostrouchov, Drew Schmidt, Lars Seemann, Marc Sossnick, and Johan Wikström. I’m also very grateful to Professor Hsu for his making available to me an advanced GPU-equipped machine, and to Professor Hao Chen for use of his multicore system.

I first started developing my Rdsm package, used in parts of this book, at the same time that Michael Kane and Jay Emerson were developing their bigmemory package. Once we discovered each other’s work, we had e-mail exchanges that I found quite valuable. In fact, in my later version, I decided to use bigmemory as a base, among other things because of its ability to use backing store. In the latter, I benefitted much from conversations with Michael, as well as with Bryan Lewis.
