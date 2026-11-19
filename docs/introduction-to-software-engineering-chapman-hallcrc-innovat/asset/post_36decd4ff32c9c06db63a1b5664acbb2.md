
Software reliability is a statistically based technique used to determine when testing is sufficient to release the software.

Management of software that is changed during integration can benefit immensely by being controlled by configuration management.

## KEYWORDS AND PHRASES

White-box testing, black-box testing, every-statement coverage, every-branch coverage, unit testing, module testing, test script, test harness, test plan, alpha testing, beta testing, data partitioning, regression testing, system testing, stress testing, performance testing, usability testing, top-down integration, bottom-up integration, big bang integration, test-driven development.

## FURTHER READING

There are many excellent general books on testing software, including two editions by Beizer (1983, 1990), Howden (1987), Myers (1979), DeMillo et al. (1987), and Marick (1997). Miller and Howden have a tutorial book on software testing that includes many of the earlier research papers in the field (Miller and Howden, 1978). Most of these classic references concentrate on procedural programs and include little information about testing object-oriented programs. Two especially informative recent books on this subject are by Whittaker, Arbon, and Carollo (2012) and Kaner and Fiedler (2013).

A discussion between Michael Donat, Jafar Husen, and Terry Coatta illustrates some issues in the practice of online game testing at the company Electronic Arts (Donat et al., 2014).

There are several other URLs for information on software testing. The STORM software testing home page at Middle Tennessee State University contains links to other websites for software testing and provides a directory of researchers in the field of software testing. The URL is http://capone.mtsu.edu/storm. The link http://www.gimpel.com points to a testing tool, PC-lint, for C and C++. This is a great aid in providing the information so helpful to users of the UNIX utility lint in terms of lack of consistency between program modules.

An interesting perspective on software integration in combination with product-line architectures in which new components are developed both for their immediate utility and for future use within a growing collection of software artifacts and systems for which these artifacts are intended to be used can be found at the following URL at the Software Engineering Institute: https://www.sei.cmu.edu/productlines/frame_report/softwaresi.htm.

Numerous examples of the test-driven development paradigm can be found in the 2003 book by Beck (2003). See also the book by Freeman and Pryce (2009).

Using “crowds” for software testing is a relatively new concept. The book by Mukesh Sharma and Rajni Padmanaban describes some issues that may arise when using this crowd testing technique for testing commercial software (Sharma et al., 2014). (Some early adopters of buggy software products that they purchased might have felt that they also were crowd testers.)

A 2005 book by Beth Gold-Bernstein and William Ruh describes software integration at an enterprise level, with a heavy stress on database integration (Gold-Bernstein and Ruh, 2005). A more recent book by Pawel Czarnecki, Integration of Services into Workflow Applications, addresses some issues in Software as a Service (SaaS) (Czarnecki, 2015). Unfortunately, there are few other readily available sources of information on software integration.

## EXERCISES

- 1. List all the black-box test cases for the source code given in Example 6.3. Which test cases do you think are the most important? Why?
- 2. List all white-box test cases for the source code given in Example 6.3. Which test cases do you think are the most important? Why?
- 3. What is the minimum number of test cases to ensure that every path in Example 6.3 is tested?
- 4. What is the minimum number of test cases to ensure that every statement in Example 6.3 is tested?
- 5. Write a test harness to exercise the testing of the code fragment in Example 6.3.
- 6. Examine a common software application. Determine a set of black-box test cases that you would use if you were in charge of testing this software.
- 7. Devise a new class to describe floating point numbers. The precision of the floating point numbers will be part of the class. The three precisions to be considered are float, double, and long double.
- 8. Assume that you have created the class described in Exercise 4. Assume also that functions have been written to perform all arithmetic operations on this class and that these functions overload the +, -, *, and / operators. What combinations of arguments must be tested for the overloaded + operator for this class?
- 9. List the special cases that should be tested for correct treatment of overloading of the + operator in Example 6.5. Also, list the special cases needed for testing of the << and assignment operators.
- 10. List all test cases that you believe are necessary to test the objects defined in Example 6.5.

## EXERCISES FOR THE MAJOR SOFTWARE PROJECT

- 1. Apply the techniques of software testing described in this chapter to the large running software example that we have been considering in this book.
- 2. Apply the techniques of software integration described in this chapter to the large running software example that we have been considering in this book.
- 3. This exercise considers the ramifications of a considerable change to the requirements on the design of the software. The first change is that the customer now wants a web-based user interface instead of one that is PC based. Determine the changes that need to be made to the requirements to have a different type of user interface, with different issues in the possible configurations (multiple operating system versions on the PC, multiple browsers, and multiple versions of HTML and Java). What changes, if any, need to be made to the software development life cycle model or the testing process as part of these changes? Are any new tools needed?
- 4. This exercise considers the ramifications of a considerable change to the requirements on the design of the software. The second change is that the customer now wants to use a cloud for data storage instead of one that is PC based. Determine the changes that need to be made to the requirements to have cloud storage for the data, with different issues in scalability and the size of the cloud that is needed for the project. Also, determine the changes that need to be made to the requirements in order to have cloud storage for the source code modules being analyzed, with different issues in scalability and the size of the cloud that is needed for the project. What changes, if any, need to be made to the software development life cycle model or the integration process as part of these changes? Are any new tools needed?

## Delivery, Installation, and Documentation

### 7.1 DELIVERY

Even the best software is of no use until it is made available to potential users. Let us suppose that the software system has been designed, developed, and tested according to the system requirements. It is now time to make the software available to its users. In this chapter we consider software as an artifact to be delivered, installed, and documented.

Of course, software may be designed for the international market, and the need for localization (changed character sets, making sure that cultural norms are not violated by any images or icons within the software, etc.) is obvious. A discussion of these issues is beyond the scope of this book.

The software is usually delivered according to one of the following three scenarios, depending on the nature of the relationship between the customer and the software development organization:

- 1. If there is a single user or a very limited number of users, then the software is usually delivered on CD or DVD, with the delivery format determined by the project's requirements. The software delivery team is responsible for making certain that the software can be given to the single user and that the software can be installed correctly on the user's machine.
- 2. If there are many potential users of the software and the software is to be sold in stores or by other retail mechanisms, the software is usually delivered on CD or DVD, with the format determined by the marketplace. The software delivery team is responsible for making certain that the software can be duplicated properly so that it can be distributed. An installation script or installer is provided by the delivery team. The responsibility for installation rests with the user.
