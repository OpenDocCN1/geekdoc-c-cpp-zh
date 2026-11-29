
- 8.9.2 Jagged Arrays 370
- 8.9.3 Two-Dimensional Array Example: Displaying Element Values 371
- 8.10 Case Study: GradeBook Using a Rectangular Array 374
- 8.11 Variable-Length Argument Lists 380
- 8.12 Using Command-Line Arguments 382
- 8.13 (Optional) Passing Arrays by Value and by Reference 384
- 8.14 Wrap-Up 388

## 9 Introduction to LINQ and the List Collection 410

- 9.1 Introduction 411
- 9.2 Querying an Array of int Values Using LINQ 412
- 9.2.1 The from Clause 414
- 9.2.2 The where Clause 415
- 9.2.3 The select Clause 415
- 9.2.4 Iterating Through the Results of the LINQ Query 415
- 9.2.5 The orderby Clause 415
- 9.2.6 Interface IEnumerable<T> 416
- 9.3 Querying an Array of Employee Objects Using LINQ 416
- 9.3.1 Accessing the Properties of a LINQ Query’s Range Variable 420
- 9.3.2 Sorting a LINQ Query’s Results by Multiple Properties 420
- 9.3.3 Any, First and Count Extension Methods 420
- 9.3.4 Selecting a Property of an Object 420
- 9.3.5 Creating New Types in the select Clause of a LINQ Query 420
- 9.4 Introduction to Collections 421
- 9.4.1 List<T> Collection 421
- 9.4.2 Dynamically Resizing a List<T> Collection 422
- 9.5 Querying the Generic List Collection Using LINQ 426
- 9.5.1 The Let Clause 428
- 9.5.2 Deferred Execution 428
- 9.5.3 Extension Methods ToArray and ToList 428
- 9.5.4 Collection Initializers 428
- 9.6 Wrap-Up 429
- 9.7 Deitel LINQ Resource Center 429

## 10 Classes and Objects: A Deeper Look 434

- 10.1 Introduction 435
- 10.2 Time Class Case Study: Throwing Exceptions 435
- 10.2.1 Time Class Declaration 436
- 10.2.2 Using Class Time1 437
- 10.3 Controlling Access to Members 439
- 10.4 Referring to the Current Object’s Members with the this Reference 440
- 10.5 Time Class Case Study: Overloaded Constructors 442
- 10.5.1 Class Time2 with Overloaded Constructors 442
- 10.5.2 Using Class Time2’s Overloaded Constructors 446
- 10.6 Default and Parameterless Constructors 448
- 10.7 Composition 449
- 10.7.1 Class Date 449
- 10.7.2 Class Employee 451
- 10.7.3 Class EmployeeTest 452
- 10.8 Garbage Collection and Destructors 453
- 10.9 static Class Members 453
- 10.10 readonly Instance Variables 457
- 10.11 Class View and Object Browser 458
- 10.11.1 Using the Class View Window 458
- 10.11.2 Using the Object Browser 459
- 10.12 Object Initializers 460
- 10.13 Operator Overloading; Introducing struct 460
- 10.13.1 Creating Value Types with struct 461
- 10.13.2 Value Type ComplexNumber 461
- 10.13.3 Class ComplexTest 463
- 10.14 Time Class Case Study: Extension Methods 464
- 10.15 Wrap-Up 467

## 11 Object-Oriented Programming: Inheritance 475

- 11.1 Introduction 476
- 11.2 Base Classes and Derived Classes 477
- 11.3 protected Members 479
- 11.4 Relationship between Base Classes and Derived Classes 480
- 11.4.1 Creating and Using a CommissionEmployee Class 481
- 11.4.2 Creating a BasePlusCommissionEmployee Class without Using Inheritance 485
- 11.4.3 Creating a CommissionEmployee—BasePlusCommissionEmployee Inheritance Hierarchy 490
- 11.4.4 CommissionEmployee—BasePlusCommissionEmployee Inheritance Hierarchy Using protected Instance Variables 493
- 11.4.5 CommissionEmployee—BasePlusCommissionEmployee Inheritance Hierarchy Using private Instance Variables 496
- 11.5 Constructors in Derived Classes 500
- 11.6 Software Engineering with Inheritance 500
- 11.7 Class object 501
- 11.8 Wrap-Up 502

## 12 OOP: Polymorphism and Interfaces 508

- 12.1 Introduction 509
- 12.2 Polymorphism Examples 511
- 12.3 Demonstrating Polymorphic Behavior 512
- 12.4 Abstract Classes and Methods 515
- 12.5 Case Study: Payroll System Using Polymorphism 517
- 12.5.1 Creating Abstract Base Class Employee 518
- 12.5.2 Creating Concrete Derived Class SalariedEmployee 520
- 12.5.3 Creating Concrete Derived Class HourlyEmployee 522
- 12.5.4 Creating Concrete Derived Class CommissionEmployee 523
- 12.5.5 Creating Indirect Concrete Derived Class BasePlusCommissionEmployee 525
- 12.5.6 Polymorphic Processing, Operator is and Downcasting 526
- 12.5.7 Summary of the Allowed Assignments Between Base-Class and Derived-Class Variables 531
- 12.6 sealed Methods and Classes 532
- 12.7 Case Study: Creating and Using Interfaces 533
- 12.7.1 Developing an IPayable Hierarchy 534
- 12.7.2 Declaring Interface IPayable 536
- 12.7.3 Creating Class Invoice 536
- 12.7.4 Modifying Class Employee to Implement Interface IPayable 538
- 12.7.5 Using Interface IPayable to Process Invoices and Employees Polymorphically 539
- 12.7.6 Common Interfaces of the .NET Framework Class Library 541
- 12.8 Wrap-Up 542

## 13 Exception Handling: A Deeper Look 547

- 13.1 Introduction 548
- 13.2 Example: Divide by Zero without Exception Handling 549
- 13.2.1 Dividing By Zero 550
- 13.2.2 Enter a Non-Numeric Denominator 551
- 13.2.3 Unhandled Exceptions Terminate the App 552
- 13.3 Example: Handling DivideByZeroExceptions and FormatExceptions 552
- 13.3.1 Enclosing Code in a try Block 554
- 13.3.2 Catching Exceptions 554
- 13.3.3 Uncaught Exceptions 555
- 13.3.4 Termination Model of Exception Handling 556
- 13.3.5 Flow of Control When Exceptions Occur 556
- 13.4 .NET Exception Hierarchy 557
- 13.4.1 Class SystemException 557
- 13.4.2 Which Exceptions Might a Method Throw? 558
- 13.5 finally Block 559
- 13.5.1 Moving Resource-Release Code to a finally Block 559
- 13.5.2 Demonstrating the finally Block 560
- 13.5.3 Throwing Exceptions Using the throw Statement 564
- 13.5.4 Rethrowing Exceptions 564
- 13.5.5 Returning After a finally Block 565
- 13.6 The using Statement 566
- 13.7 Exception Properties 567
- 13.7.1 Property InnerException 567
- 13.7.2 Other Exception Properties 568
- 13.7.3 Demonstrating Exception Properties and Stack Unwinding 568
- 13.7.4 Throwing an Exception with an InnerException 570
- 13.7.5 Displaying Information About the Exception 571
- 13.8 User-Defined Exception Classes 571
- 13.9 Checking for null References: Introducing C# 6's ?. Operator 575
- 13.9.1 Null-Conditional Operator (?.) 575
- 13.9.2 Revisiting Operators is and as 576
- 13.9.3 Nullable Types 576
- 13.9.4 Null Coalescing Operator (??) 577
- 13.10 Exception Filters and the C# 6 when Clause 577
- 13.11 Wrap-Up 578

## 14 Graphical User Interfaces with Windows Forms: Part 1 584

- 14.1 Introduction 585
- 14.2 Windows Forms 586
- 14.3 Event Handling 588
- 14.3.1 A Simple Event-Driven GUI 589
- 14.3.2 Auto-Generated GUI Code 591
- 14.3.3 Delegates and the Event-Handling Mechanism 593
- 14.3.4 Another Way to Create Event Handlers 594
- 14.3.5 Locating Event Information 595
- 14.4 Control Properties and Layout 596
- 14.4.1 Anchoring and Docking 597
- 14.4.2 Using Visual Studio To Edit a GUI's Layout 599
- 14.5 Labels, TextBoxes and Buttons 600
- 14.6 GroupBoxes and Panels 603
- 14.7 CheckBoxes and RadioButtons 606
- 14.7.1 CheckBoxes 606
- 14.7.2 Combining Font Styles with Bitwise Operators 608
- 14.7.3 RadioButtons 609
- 14.8 PictureBoxes 614
- 14.9 ToolTips 617
- 14.10 NumericUpDown Control 618
- 14.11 Mouse Event Handling 621
- 14.12 Keyboard Event Handling 623
- 14.13 Wrap-Up 627

## 15 Graphical User Interfaces with Windows Forms: Part 2 637

- 15.1 Introduction 638
- 15.2 Menus 638
- 15.3 MonthCalendar Control 648
- 15.4 DateTimePicker Control 649
- 15.5 LinkLabel Control 652
- 15.6 ListBox Control 655
- 15.7 CheckedListBox Control 660
- 15.8 ComboBox Control 663
- 15.9 TreeView Control 667
- 15.10 ListView Control 673
- 15.11 TabControl Control 679
- 15.12 Multiple Document Interface (MDI) Windows 683
- 15.13 Visual Inheritance 691
- 15.14 User-Defined Controls 696
- 15.15 Wrap-Up 699

## 16 Strings and Characters: A Deeper Look 707

- 16.1 Introduction 708
- 16.2 Fundamentals of Characters and Strings 709
- 16.3 string Constructors 710
- 16.4 string Indexer, Length Property and CopyTo Method 711
- 16.5 Comparing strings 712
- 16.6 Locating Characters and Substrings in strings 716
- 16.7 Extracting Substrings from strings 719
- 16.8 Concatenating strings 720
- 16.9 Miscellaneous string Methods 720
- 16.10 Class StringBuilder 722
- 16.11 Length and Capacity Properties, EnsureCapacity Method and Indexer of Class StringBuilder 723
- 16.12 Append and AppendFormat Methods of Class StringBuilder 725
- 16.13 Insert, Remove and Replace Methods of Class StringBuilder 727
- 16.14 Char Methods 730
- 16.15 Introduction to Regular Expressions (Online) 732
- 16.16 Wrap-Up 732

## 17 Files and Streams 739

- 17.1 Introduction 740
- 17.2 Files and Streams 740
- 17.3 Creating a Sequential-Access Text File 741
- 17.4 Reading Data from a Sequential-Access Text File 750
- 17.5 Case Study: Credit-Inquiry Program 754
- 17.6 Serialization 759
- 17.7 Creating a Sequential-Access File Using Object Serialization 760
- 17.8 Reading and Deserializing Data from a Binary File 764
- 17.9 Classes File and Directory 767
- 17.9.1 Demonstrating Classes File and Directory 768
- 17.9.2 Searching Directories with LINQ 771
- 17.10 Wrap-Up 775
