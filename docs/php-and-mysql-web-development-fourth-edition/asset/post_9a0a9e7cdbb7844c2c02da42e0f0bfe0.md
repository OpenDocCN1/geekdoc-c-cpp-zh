
- 7.4.6 Using Result Set Metadata . . . . . . . . . . . . . . . . 400

- 7.4.7 Encoding Special Characters and Binary Data . . . . . . . . . . 405

### 7.5 An Interactive Statement-Execution Program . . . . . . . . . . . . 409

### 7.6 Writing Clients That Include SSL Support . . . . . . . . . . . . . 410

### 7.7 Using the Embedded Server Library . . . . . . . . . . . . . . . . 416

- 7.7.1 Writing an Embedded Server Application . . . . . . . . . . . . . 416

- 7.7.2 Producing the Application Executable Binary . . . . . . . . . . . 419

### 7.8 Using Multiple-Statement Execution . . . . . . . . . . . . . . . . 420

### 7.9 Using Server-Side Prepared Statements . . . . . . . . . . . . . . . 422

## 8 Writing MySQL Programs Using Perl DBI . . . . . . . . . . . . . . . 435

### 8.1 Perl Script Characteristics . . . . . . . . . . . . . . . . . . . 436

### 8.2 Perl DBI Overview . . . . . . . . . . . . . . . . . . . . . . . . 437

- 8.2.1 DBI Data Types . . . . . . . . . . . . . . . . . . . . . . . . 437

- 8.2.2 A Simple DBI Script . . . . . . . . . . . . . . . . . . . . . . 437

- 8.2.3 Handling Errors . . . . . . . . . . . . . . . . . . . . . . . . 443

- 8.2.4 Handling Statements That Modify Rows . . . . . . . . . . . . . . 446

- 8.2.5 Handling Statements That Return a Result Set . . . . . . . . . . . 447

- 8.2.6 Quoting Special Characters in Statement Strings . . . . . . . . . 457

- 8.2.7 Placeholders and Prepared Statements . . . . . . . . . . . . . . 460

- 8.2.8 Binding Query Results to Script Variables . . . . . . . . . . . . 463

- 8.2.9 Specifying Connection Parameters . . . . . . . . . . . . . . . . 464

- 8.2.10 Debugging . . . . . . . . . . . . . . . . . . . . . . . . . . 468

- 8.2.11 Using Result Set Metadata . . . . . . . . . . . . . . . . . . . 471

- 8.2.12 Performing Transactions . . . . . . . . . . . . . . . . . . . . 475

### 8.3 Putting DBI to Work . . . . . . . . . . . . . . . . . . . . . . . 477

- 8.3.1 Generating the Historical League Directory . . . . . . . . . . . . 478

- 8.3.2 Sending Membership Renewal Notices . . . . . . . . . . . . . . . 484

- 8.3.3 Historical League Member Entry Editing . . . . . . . . . . . . . . 490

- 8.3.4 Finding Historical League Members with Common Interests . . . . . 496

- 8.3.5 Putting the Historical League Directory Online . . . . . . . . . . 497

### 8.4 Using DBI in Web Applications . . . . . . . . . . . . . . . . . . . 500

- 8.4.1 Setting Up Apache for CGI Scripts . . . . . . . . . . . . . . . . 502

- 8.4.2 A Brief CGI.pm Primer . . . . . . . . . . . . . . . . . . . . . 503

- 8.4.3 Connecting to the MySQL Server from Web Scripts . . . . . . . . . 510

- 8.4.4 A Web-Based Database Browser . . . . . . . . . . . . . . . . . . 513

- 8.4.5 A Grade-Keeping Project Score Browser . . . . . . . . . . . . . . 517

- 8.4.6 Historical League Common-Interest Searching . . . . . . . . . . . . 521

## 9 Writing MySQL Programs Using PHP . . . . . . . . . . . . . . . . . 527

### 9.1 PHP Overview . . . . . . . . . . . . . . . . . . . . . . . . . . 529

- 9.1.1 A Simple PHP Script . . . . . . . . . . . . . . . . . . . . . . 531

- 9.1.2 Using PHP Library Files for Code Encapsulation . . . . . . . . . . 534

- 9.1.3 A Simple Data-Retrieval Page . . . . . . . . . . . . . . . . . . 539

- 9.1.4 Processing Statement Results . . . . . . . . . . . . . . . . . 543

- 9.1.5 Testing for NULL Values in Query Results . . . . . . . . . . . 547

- 9.1.6 Using Prepared Statements . . . . . . . . . . . . . . . . . . 547

- 9.1.7 Using Placeholders to Handle Data Quoting Issues . . . . . . . . 548

- 9.1.8 Handling Errors . . . . . . . . . . . . . . . . . . . . . . . 550

### 9.2 Putting PHP to Work . . . . . . . . . . . . . . . . . . . . . . 552

- 9.2.1 An Online Score-Entry Application . . . . . . . . . . . . . . . 552

- 9.2.2 Creating an Interactive Online Quiz . . . . . . . . . . . . . . 565

- 9.2.3 Historical League Online Member Entry Editing . . . . . . . . . . 570

## III: MySQL Administration

## 10 Introduction to MySQL Administration . . . . . . . . . . . . . . . 579

### 10.1 MySQL Components . . . . . . . . . . . . . . . . . . . . . . . 580

### 10.2 General MySQL Administration . . . . . . . . . . . . . . . . . 581

### 10.3 Access Control and Security . . . . . . . . . . . . . . . . . . 582

### 10.4 Database Maintenance, Backups, and Replication . . . . . . . . . . 582

## 11 The MySQL Data Directory . . . . . . . . . . . . . . . . . . . . . 585

### 11.1 Location of the Data Directory . . . . . . . . . . . . . . . . . 586

### 11.2 Structure of the Data Directory . . . . . . . . . . . . . . . . . 587

- 11.2.1 How the MySQL Server Provides Access to Data . . . . . . . . . . . 588

- 11.2.2 Representation of Databases in the Filesystem . . . . . . . . . . . 590

- 11.2.3 Representation of Tables in the Filesystem . . . . . . . . . . . . 590

- 11.2.4 Representation of Views and Triggers in the Filesystem . . . . . . . 592

- 11.2.5 How SQL Statements Map onto Table File Operations . . . . . . . . . 592

- 11.2.6 Operating System Constraints on Database Object Names . . . . . . . 593

- 11.2.7 Factors That Affect Maximum Table Size . . . . . . . . . . . . . . 596

- 11.2.8 Implications of Data Directory Structure for System Performance . . . 597

- 11.2.9 MySQL Status and Log Files . . . . . . . . . . . . . . . . . . . 599

### 11.3 Relocating Data Directory Contents . . . . . . . . . . . . . . . 602

- 11.3.1 Relocation Methods . . . . . . . . . . . . . . . . . . . 602

- 11.3.2 Relocation Precautions . . . . . . . . . . . . . . . . . 603

- 11.3.3 Assessing the Effect of Relocation . . . . . . . . . . . 603

- 11.3.4 Relocating the Entire Data Directory . . . . . . . . . . 604

- 11.3.5 Relocating Individual Databases . . . . . . . . . . . . 604

- 11.3.6 Relocating Individual Tables . . . . . . . . . . . . . . 606

- 11.3.7 Relocating the InnoDB Shared Tablespace . . . . . . . . 606

- 11.3.8 Relocating Status and Log Files . . . . . . . . . . . . 607

## 12 General MySQL Administration . . . . . . . . . . . . . . . . 609

### 12.1 Securing a New MySQL Installation . . . . . . . . . . . . . 610

- 12.1.1 Establishing Passwords for the Initial MySQL Accounts . . 610

- 12.1.2 Setting Up Passwords for a Second Server . . . . . . . . 615

### 12.2 Arranging for MySQL Server Startup and Shutdown . . . . . . 616

- 12.2.1 Running the MySQL Server On Unix . . . . . . . . . . . . 616

- 12.2.2 Running the MySQL Server On Windows . . . . . . . . . . 621

- 12.2.3 Specifying Server Startup Options . . . . . . . . . . . . 624

- 12.2.4 Stopping the Server . . . . . . . . . . . . . . . . . . 626

- 12.2.5 Restarting Control of the Server When You Cannot Connect to It . 626

### 12.3 Controlling How the Server Listens for Connections . . . . . 629

### 12.4 Managing MySQL User Accounts . . . . . . . . . . . . . . . 630

- 12.4.1 High-Level MySQL Account Management . . . . . . . . . . . 631

- 12.4.2 Granting Privileges . . . . . . . . . . . . . . . . . . 634

- 12.4.3 Displaying Account Privileges . . . . . . . . . . . . . . 643

- 12.4.4 Revoking Privileges and Removing Users . . . . . . . . . . 643

- 12.4.5 Changing Passwords or Resetting Lost Passwords . . . . . 644

### 12.5 Maintaining Logs . . . . . . . . . . . . . . . . . . . . . 645

- 12.5.1 The Error Log . . . . . . . . . . . . . . . . . . . . . 648

- 12.5.2 The General Query Log . . . . . . . . . . . . . . . . . 649

- 12.5.3 The Slow-Query Log . . . . . . . . . . . . . . . . . . . 649

- 12.5.4 The Binary Log and the Binary Log Index File . . . . . . . 650

- 12.5.5 The Relay Log and the Relay Log Index File . . . . . . . . 652

- 12.5.6 Using Log Tables . . . . . . . . . . . . . . . . . . . . 652

- 12.5.7 Log Management . . . . . . . . . . . . . . . . . . . . . 653

### 12.6 Tuning the Server . . . . . . . . . . . . . . . . . . . . . 660

- 12.6.1 Checking and Setting System Variable Values . . . . . . . . 661

- 12.6.2 General-Purpose System Variables . . . . . . . . . . . . . 665

- 12.6.3 Checking Status Variable Values . . . . . . . . . . . . . 667
