
- 8.4  Creating Box Plots  234
- 8.5  Creating Scatter Plots  236
- 8.6  Creating Series Plots  238
- 8.7  Creating Fitted Curves  240
- 8.8  Controlling Axes and Reference Lines  242
- 8.9  Controlling Legends and Insets  244
- 8.10  Customizing Graph Attributes  246
- 8.11  Creating Paneled Graphs  248
- 8.12  Specifying Image Properties and Saving Graphics Output  250

## Chapter 9  Using Basic Statistical Procedures  253

- 9.1  Examining the Distribution of Data with PROC UNIVARIATE  254
- 9.2  Creating Statistical Graphics with PROC UNIVARIATE  256
- 9.3  Producing Statistics with PROC MEANS  258
- 9.4  Testing Means with PROC TTEST  260
- 9.5  Creating Statistical Graphics with PROC TTEST  262
- 9.6  Testing Categorical Data with PROC FREQ  264
- 9.7  Creating Statistical Graphics with PROC FREQ  266
- 9.8  Examining Correlations with PROC CORR  268
- 9.9  Creating Statistical Graphics with PROC CORR  270
- 9.10  Using PROC REG for Simple Regression Analysis  272
- 9.11  Creating Statistical Graphics with PROC REG  274
- 9.12  Using PROC ANOVA for One-Way Analysis of Variance  276
- 9.13  Reading the Output of PROC ANOVA  278

## Chapter 10  Exporting Your Data  281

- 10.1  Methods for Exporting Your Data  282
- 10.2  Writing Files Using the Export Wizard  284
- 10.3  Writing Delimited Files with the EXPORT Procedure  286
- 10.4  Writing Microsoft Excel Files with the EXPORT Procedure  288
- 10.5  Writing Raw Data Files with the DATA Step  290
- 10.6  Writing Delimited and HTML Files Using ODS  292

## Chapter 11  Debugging Your SAS Programs  295

- 11.1  Writing SAS Programs That Work  296
- 11.2  Fixing Programs That Don't Work  298
- 11.3  Searching for the Missing Semicolon  300
- 11.4  Note: INPUT Statement Reached Past the End of a Line  302
- 11.5  Note: Lost Card  304
- 11.6  Note: Invalid Data  306
- 11.7  Note: Missing Values Were Generated  308
- 11.8  Note: Numeric Values Have Been Converted to Character (or Vice Versa)  310
- 11.9  DATA Step Produces Wrong Results but No Error Message  312
- 11.10  Error: Invalid Option, Error: The Option Is Not Recognized, or Error: Statement Is Not Valid  314
- 11.11  Note: Variable Is Uninitialized or Error: Variable Not Found  316
- 11.12  SAS Truncates a Character Variable  318
- 11.13  SAS Stops in the Middle of a Program  320
- 11.14  SAS Runs Out of Memory or Disk Space  322
- Appendix Coming to SAS from SQL  325
- Index  331

## Acknowledgments

As hard as we have worked on this book, we could never have done it alone. Many people at SAS helped make this book what it is. To our many hard-working reviewers: Amber Elam, Dan Heath, Chris Hemeddinger, Anthony House, Sanjay Matange, Lelia McConnell, Sandy Owens, Peter Ruzsa, David Schlotzhauer, Jan Squillace, and Grace Whiteis, we say, “Thanks for hanging in there with us.” To our copyeditor, Mary Beth Steinbach, and our designers, Patrice Cherry and Jennifer Dilley, “Thanks for making us look good.” To our technical publishing specialist, Candy Farrell, “Thanks for straightening out our quotation marks, squeezing in those last few sentences, and finding those missing images.” To our marketing specialists, Stacey Hamilton and Aimee Rodriguez, “Go, girls, go!” And last but not least we would like to thank—faster than a speeding deadline, stronger than Microsoft Word, able to leap tall drafts in a single bound—our editor-in-chief, Julie Platt; managing editor, Mary Beth Steinbach; and acquisitions editor, Stephanie Joyner.

Outside the walls of SAS many other people also contributed to this book. In particular we would like to thank our readers. We love meeting you at conferences even if we seem a little shy. Without you, of course, there would be no reason to keep writing. Most of all we would like to thank our families for their understanding and support.

## Introducing SAS Software

SAS software is used by millions of people all over the world—in over 134 countries, at over 60,000 sites. SAS (pronounced sass) is both a company and software. When people say SAS, they sometimes mean the software running on their computers and sometimes mean the company.

People often ask what SAS stands for. Originally the letters S-A-S stood for Statistical Analysis System (not to be confused with Scandinavian Airlines System, San Antonio Shoemakers, or the Society for Applied Spectroscopy). SAS products have become so diverse that several years back SAS officially dropped the name Statistical Analysis System, now outgrown, and became simply SAS.

**SAS products** The roots of SAS software reach back to the 1970s when it started out as a software package for statistical analysis, but SAS didn't stop there. By the mid-1980s SAS had already branched out into graphics, online data entry, and compilers for the C programming language. In the 1990s the SAS family tree grew to include tools for visualizing data, administering data warehouses, and building interfaces to the World Wide Web. In the new century, SAS has continued to grow with products designed for cleansing messy data, discovering and developing drugs, and detecting money laundering. Just as AT&T is now more than telephones and telegraphs, SAS is more than statistics.

While SAS has a diverse family of products, most of these products are integrated; that is, they can be put together like building blocks to construct a seamless system. For example, you might use SAS/ACCESS software to read data stored in an external database such as Oracle, analyze it using SAS/ETS software (business modeling and forecasting), use ODS Graphics to produce sophisticated plots, and then forward the results in an e-mail message to your colleagues, all in a single computer program. To find out more about products available from SAS, see the Web site

www.sas.com

**Operating environments** SAS software runs in a wide range of operating environments. You can take a program written on a personal computer and run it on a mainframe after changing only the file-handling statements specific to each operating environment. And because SAS programs are as portable as possible, SAS programmers are as portable as possible too. If you know SAS in one operating environment, you can switch to another operating environment without having to relearn SAS.

**SASware Ballot** SAS puts a high percentage of its revenue into research and development, and each year SAS users help determine how that money will be spent by voting on the SASware Ballot. The ballot is a list of suggestions for new features and enhancements. All SAS users are eligible to vote and thereby influence the future development of SAS software. You can even make your own suggestions for the SASware Ballot by sending e-mail to

suggest@sas.com

## About This Book

**Who needs this book**  This book is for all new SAS users in business, government, and academia, or for anyone who will be conducting data analysis using SAS software. You need no prior experience with SAS, but if you have some experience you may still find this book useful for learning techniques you missed or for reference.

**What this book covers**  This book introduces you to the SAS language with lots of practical examples, clear and concise explanations, and as little technical jargon as possible. Most of the features covered here come from Base SAS, which contains the core of features used by all SAS programmers. One exception is chapter 9, which includes procedures from SAS/STAT. Other exceptions appear in chapters 2 and 10, which cover importing and exporting data from other types of software; some methods require SAS/ACCESS Interface to PC Files.

We have tried to include every feature of Base SAS that a beginner is likely to need. Some readers may be surprised that certain topics, such as macros, are included because they are normally considered advanced. But they appear here because sometimes new users need them. However, that doesn't mean that you need to know everything in this book. On the contrary, this book is designed so you can read just those sections you need to solve your problems. Even if you read this book from cover to cover, you may find yourself returning to refresh your memory as new programming challenges arise.

**What this book does not cover**  To use this book you need no prior knowledge of SAS, but you must know something about your local computer and operating environment. The SAS language is virtually the same from one operating environment to another, but some differences are unavoidable. For example, every operating environment has a different way of storing and accessing files. Also, some operating environments have more of a capacity for interactive computing than others. Your employer may have rules limiting the size of files you can print. This book addresses operating environments as much as possible, but no book can answer every question about your local system. You must have either a working knowledge of your operating environment or someone you can turn to with questions.

This book is not a replacement for the SAS Help and Documentation, or the many SAS publications. Sooner or later you'll need to go to these and other sources to learn details not covered in this book.

We cover only a few of the many SAS statistical procedures. Fortunately, the statistical procedures share many of the same statements, options, and output, so these few can serve as an introduction to the others. Once you have read chapter 9, we think that other statistical procedures will feel familiar.

Unfortunately, a book of this type cannot provide a thorough introduction to statistical concepts such as degrees of freedom, or crossed and nested effects. There are underlying assumptions about your data that must be met for the tests to be valid. Experimental design and careful selection of the models are critical. Interpretation of the results can often be difficult and subjective. We assume that readers who are interested in statistical computing already know something about statistics. People who want to use statistical procedures but are unfamiliar with these concepts should consult a statistician, seek out an introductory statistics text, or, better yet, take a course in statistics.
