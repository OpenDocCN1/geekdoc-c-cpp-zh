
### 3.6 Manual P/Invoke Parameter Passing 100

- 3.6.1 The Marshal Class 101
- 3.6.2 Copying to Native Memory 102
- 3.6.3 Fine-Tuning Structures with the MarshalAs Attribute 105

### 3.7 Communicating between Native and Managed Code 108

- 3.7.1 The MessageWindow Class 108
- 3.7.2 Other Ways to Communicate between Native and Managed Code 111

### 3.8 Comparing P/Invoke Support 112

- 3.8.1 Windows CE-Specific Differences 112
- 3.8.2 .NET Compact Framework Implementation Details 113

### 3.9 Conclusion 113

## 4 Data Binding to Controls 115

### 4.1 Data Binding 115

- 4.1.1 Data-Bindable Controls 117
- 4.1.2 Data-Bindable Objects 119

### 4.2 Complex Data Binding 124

- 4.2.1 Using Complex Data Binding with ComboBox Controls 125

### 4.3 Simple Data Binding 126

- 4.3.1 The BindingsCollection Property 126
- 4.3.2 Formatting and Parsing 129

### 4.4 The DataGrid Control 132

- 4.4.1 Using Complex Data Binding with the DataGrid Control 136
- 4.4.2 Styling the Display of Data in a DataGrid Control 137
- 4.4.3 Creating Table and Column Styles 139
- 4.4.4 Creating Styles at Runtime 142
- 4.4.5 Responding to User Input 144
- 4.4.6 Using Simple Data Binding with the DataGrid Control 149
- 4.4.7 Accessing DataGrid Information 149
- 4.4.8 Providing Drill-Down Capability 155
- 4.4.9 Providing In-Place Editing Capability 161
- 4.4.10 Providing Automated In-Place Editing Capability 167

### 4.5 Conclusion 177

## 5 Storage 179

### 5.1 Smart-Device Data Storage 179

- 5.1.1 Installable File Systems 181
- 5.1.2 The Windows CE File System 182
- 5.1.3 ROM-Based Files 182

### 5.2 File I/O 183

- 5.2.1 The File and Directory Classes 184
- 5.2.2 Byte-Level I/O 185
- 5.2.3 Higher-Level I/O 187
- 5.2.4 Encoding and Decoding Data 190
- 5.2.5 Using the I/O Classes 191
- 5.2.6 Text File I/O 193
- 5.2.7 Binary File I/O 196
- 5.2.8 Writing Binary Data 197
- 5.2.9 Reading Binary Data 199
- 5.2.10 Binary I/O and Structures 200
- 5.2.11 XML File I/O 203
- 5.2.12 Easier XML Serialization 210

### 5.3 Registry Access 213

- 5.3.1 Opening and Creating Registry Keys 214
- 5.3.2 Reading and Writing Registry Values 215
- 5.3.3 Updating the Storage Sample Application to Use the Registry 217

### 5.4 Conclusion 221

## 6 ADO.NET Programming 223

### 6.1 Examining ADO.NET 226

- 6.1.1 A Layered Approach 227
- 6.1.2 The ADO.NET Classes 229
- 6.1.3 ADO.NET Error Handling 234

### 6.2 Working with Data Sets 236

- 6.2.1 Creating and Accessing DataSet, DataTable, and DataView Objects 237
- 6.2.2 Data Binding 241
- 6.2.3 Reading and Writing a Data Set as XML 252

### 6.3 Microsoft SQL Server CE 254

- 6.3.1 SQL Server CE Files 255
- 6.3.2 SQL Server CE Syntax 256
- 6.3.3 SQL Server CE Query Analyzer 259
- 6.3.4 Creating a SQL Server CE Database 261
- 6.3.5 Populating a SQL Server CE Database 263
- 6.3.6 Retrieving and Displaying Data 266
- 6.3.7 Updating a SQL Server CE Database 275
- 6.3.8 The SqlCeDataAdapter Class 276
- 6.3.9 Querying Schema Information 282

### 6.4 Microsoft SQL Server 287

- 6.4.1 Connecting to SQL Server 289
- 6.4.2 Creating Command Objects 297
- 6.4.3 Using SQL Server Stored Procedures 297
- 6.4.4 Using Stored Procedures with DataSet Objects 303
- 6.4.5 DataSet Objects and Concurrency 307
- 6.4.6 Using Multi SELECT Stored Procedures 307
- 6.4.7 Working with Typed Data Sets 310

### 6.5 Web Services 318

- 6.5.1 XML, XSD, and SOAP 319
- 6.5.2 A Web Services Application 321
- 6.5.3 A Web Services Client Application 331

### 6.6 Conclusion 335

## 7 LINQ 337

### 7.1 Overview 337

- 7.1.1 Set Classes in .NET 340
- 7.1.2 LINQ in the Compact Framework 341
- 7.1.3 Deferred Execution 343

### 7.2 The Sample Application 344

- 7.2.1 LINQ to Datasets 348
- 7.2.2 LINQ to Objects 355
- 7.2.3 Business Object Properties 366
- 7.2.4 The Hybrid Version 374

### 7.3 LINQ to XML 378

### 7.4 Conclusion 383

## 8 Synchronizing Mobile Data 385

### 8.1 Understanding SQL Server CE Synchronization 387

- 8.1.1 Three Synchronization Mechanisms 388
- 8.1.2 IIS Connectivity 389
- 8.1.3 Database Connectivity 390

### 8.2 Installing Remote Data Connectivity 392

- 8.2.1 Creating the Virtual Directory 392
- 8.2.2 Configuring Additional Components 396

### 8.3 Using RDA 397

- 8.3.1 RDA Capabilities and Overhead 397
- 8.3.2 Programming for RDA 398

### 8.4 Using Merge Replication 409

- 8.4.1 Using Good Design to Avoid Synchronization Failures 410
- 8.4.2 Configuring Merge Replication 415
- 8.4.3 Programming for Merge Replication 416

### 8.5 Choosing between Merge Replication and RDA 424

### 8.6 Using Data Synchronization Services 424

- 8.6.1 Understanding Data Synchronization Service Requirements 425
- 8.6.2 Building a Data Synchronization Service 427

### 8.7 Conclusion 448

## 9 The Remote API 451

### 9.1 RAPI Fundamentals 451

- 9.1.1 Available RAPI Functions 452
- 9.1.2 Building .NET ActiveSync Applications 452
- 9.1.3 RAPI Startup and Shutdown 458

### 9.2 Accessing the Object Store 470

- 9.2.1 Using RAPI to Access Device Files 471
- 9.2.2 Remote Access to Device Registry Entries 486
- 9.2.3 Remote Access to Device Property Databases 496

### 9.3 Detecting Changes in Device Connection State 499

- 9.3.1 The Auto-Start Approach 500
- 9.3.2 The Callback Approach 501

### 9.4 Loading Programs and DLLs 507

- 9.4.1 Running Device-Side Programs 508
- 9.4.2 Loading Device-Side DLLs 509

### 9.5 Conclusion 514

## 10 Windows Communication Foundation 515

### 10.1 What Is WCF? 515

- 10.1.1 WCF Terminology 518
- 10.1.2 WCF in the .NET Compact Framework 522

### 10.2 Creating a WCF Service 523

- 10.2.1 Generating the Code 523
- 10.2.2 Making a Windows Mobile-Compatible WCF Service 525
- 10.2.3 Setting the Host Address 526
- 10.2.4 SmartMeter: A Sample WCF Service 530

### 10.3 Creating a WCF Client in Windows Mobile 538

- 10.3.1 WCF Client Namespaces and Assemblies 538
- 10.3.2 Generating the WCF Client Proxy 539
- 10.3.3 Instantiating a WCF Client 541
- 10.3.4 Accessing the WCF Service 542
- 10.3.5 WCF Client Sample: ReadSmartMeter 542

### 10.4 Conclusion 546

## 11 Creating Graphical Output 549

### 11.1 An Introduction to .NET Compact Framework Graphics 549

- 11.1.1 Drawing Surfaces 551
- 11.1.2 Drawing Function Families 553
- 11.1.3 .NET Compact Framework Graphics 555

### 11.2 Drawing on the Display Screen 561

- 11.2.1 Accessing a Graphics Object 562
- 11.2.2 Drawing in Controls 564
- 11.2.3 The Paint Event 566
- 11.2.4 Non-Paint Event Drawing 568

### 11.3 Raster Graphics 570

- 11.3.1 Specifying Colors 570
- 11.3.2 Creating Brushes 577
- 11.3.3 Creating Bitmaps 579
- 11.3.4 Drawing Bitmaps 591
- 11.3.5 A Sample Program: ShowBitmap 596

### 11.4 Vector Graphics 602

- 11.4.1 Creating Pens 604
- 11.4.2 A Game: JaspersDots 605

### 11.5 Conclusion 619

## 12 Text and Fonts 621

### 12.1 Drawing Text 621

- 12.1.1 Text-Drawing Support in the .NET Compact Framework 622
- 12.1.2 The DrawString Method 623
- 12.1.3 A Sample Program: SimpleDrawString 624

### 12.2 Font Selection 625

- 12.2.1 The Font Property of Controls 626
- 12.2.2 Enumerating Fonts 627
- 12.2.3 A Sample Program: FontPicker 627
- 12.2.4 A Sample Program: RotateText 628

### 12.3 Placing Text 632

- 12.3.1 Text Size and the MeasureString Method 633
- 12.3.2 A Sample Program: MeasureString 634
- 12.3.3 Text Alignment 635
- 12.3.4 A Sample Program: TextAlign 636

### 12.4 Conclusion 640

## A Hungarian Notation for .NET Programs 641

### A.1 Goals and Objectives 642

### A.2 Guidelines 642

### A.3 .NET Naming Guidelines 644

### A.4 Hungarian Notation 646

- A.4.1 Our Use of Hungarian Notation 647
- A.4.2 The m_ Prefix for Private Data 647
- A.4.3 Hungarian Prefixes for CTS Value Types 649

## B Windows API Allocation and Cleanup Functions 659

## Index 669
