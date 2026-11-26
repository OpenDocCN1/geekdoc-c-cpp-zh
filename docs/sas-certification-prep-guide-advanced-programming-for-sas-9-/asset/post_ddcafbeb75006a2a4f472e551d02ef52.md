
- Controlling Execution . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 280
- Controlling Output . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 282
- Testing and Evaluating Performance . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 285
- Resetting Options . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 287
- Using Dictionary Tables . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 289
- Additional Features . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 293
- Summary . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 293
- Quiz . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 296

## PART 2 SAS Macro Language 301

### Chapter 9 • Introducing Macro Variables . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 303

- Overview . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 304
- Basic Concepts . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 305
- Using Automatic Macro Variables . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 308
- Using User-Defined Macro Variables . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 310
- Processing Macro Variables . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 312
- Displaying Macro Variable Values in the SAS Log . . . . . . . . . . . . . . . . . . . . . . . 315
- Using Macro Functions to Mask Special Characters . . . . . . . . . . . . . . . . . . . . . . 318
- Using Macro Functions to Manipulate Character Strings . . . . . . . . . . . . . . . . . . . 322
- Using SAS Functions with Macro Variables . . . . . . . . . . . . . . . . . . . . . . . . . . . 330
- Combining Macro Variable References with Text . . . . . . . . . . . . . . . . . . . . . . . . 332
- Summary . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 336
- Quiz . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 339

### Chapter 10 • Processing Macro Variables at Execution Time . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 343

- Overview . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 344
- Creating a Macro Variable During DATA Step Execution . . . . . . . . . . . . . . . . . . . . 345
- Creating Multiple Macro Variables During DATA Step Execution . . . . . . . . . . . . . . . . 360
- Referencing Macro Variables Indirectly . . . . . . . . . . . . . . . . . . . . . . . . . . . . 363
- Obtaining Macro Variable Values During DATA Step Execution . . . . . . . . . . . . . . . . . 369
- Creating Macro Variables During PROC SQL Step Execution . . . . . . . . . . . . . . . . . . 371
- Working with PROC SQL Views . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 378
- Using Macro Variables in SCL Programs . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 379
- Summary . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 381
- Quiz . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 385

### Chapter 11 • Creating and Using Macro Programs . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 389

- Overview . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 390
- Basic Concepts . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 391
- Developing and Debugging Macros . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 397
- Using Macro Parameters . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 400
- Understanding Symbol Tables . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 406
- Processing Statements Conditionally . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 415
- Processing Statements Iteratively . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 426
- Using Arithmetic and Logical Expressions . . . . . . . . . . . . . . . . . . . . . . . . . . . . 430
- Summary . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 433
- Quiz . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 437

### Chapter 12 • Storing Macro Programs . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 441

- Overview . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 442
- Understanding Session-Compiled Macros . . . . . . . . . . . . . . . . . . . . . . . . . . . . 442
- Storing Macro Definitions in External Files . . . . . . . . . . . . . . . . . . . . . . . . . . . 443
- Storing Macro Definitions in Catalog SOURCE Entries . . . . . . . . . . . . . . . . . . . . . 446
- Using the Autocall Facility . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 450
- Using Stored Compiled Macros . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 454
- Summary . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 460
- Quiz . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 462

## PART 3 Advanced SAS Programming Techniques . . . . . . . . . . . . . . . . . . 467

### Chapter 13 • Creating Samples and Indexes . . . . . . . . . . . . . . . . . . . . 469

- Overview . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 470
- Creating a Systematic Sample from a Known Number of Observations . . . . . . 471
- Creating a Systematic Sample from an Unknown Number of Observations . . . . 473
- Creating a Random Sample with Replacement . . . . . . . . . . . . . . . . . . . 474
- Creating a Random Sample without Replacement . . . . . . . . . . . . . . . . . . 477
- Using Indexes . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 479
- Creating Indexes in the DATA Step . . . . . . . . . . . . . . . . . . . . . . . . . . . 480
- Managing Indexes with PROC DATASETS . . . . . . . . . . . . . . . . . . . . . . . 483
- Managing Indexes with PROC SQL . . . . . . . . . . . . . . . . . . . . . . . . . . . 485
- Documenting and Maintaining Indexes . . . . . . . . . . . . . . . . . . . . . . . . . 486
- Summary . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 491
- Quiz . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 496

### Chapter 14 • Combining Data Vertically . . . . . . . . . . . . . . . . . . . . . 501

- Overview . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 502
- Using a FILENAME Statement . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 503
- Using an INFILE Statement . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 506
- Appending SAS Data Sets . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 514
- Additional Features . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 522
- Summary . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 523
- Quiz . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 526

### Chapter 15 • Combining Data Horizontally . . . . . . . . . . . . . . . . . . . . 533

- Overview . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 534
- Reviewing Terminology . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 535
- Working with Lookup Values Outside of SAS Data Sets . . . . . . . . . . . . . . . . 539
- Combining Data with the DATA Step Match-Merge . . . . . . . . . . . . . . . . . . . 541
- Using PROC SQL to Join Data . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 545
- Comparing DATA Step Match-Merges and PROC SQL Joins . . . . . . . . . . . . . . . 546
- Combining Summary Data and Detail Data . . . . . . . . . . . . . . . . . . . . . . . 555
- Using an Index to Combine Data . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 561
- Using a Transactional Data Set . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 566
- Summary . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 569
- Quiz . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 574

### Chapter 16 • Using Lookup Tables to Match Data . . . . . . . . . . . . . . . . 579

- Overview . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 580
- Using Multidimensional Arrays . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 581
- Using Stored Array Values . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 584
- Using PROC TRANSPOSE . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 590
- Merging the Transposed Data Set . . . . . . . . . . . . . . . . . . . . . . . . . . . . 595
- Using Hash Objects as Lookup Tables . . . . . . . . . . . . . . . . . . . . . . . . . . 600
- Summary . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 613
- Quiz . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 619

### Chapter 17 • Formatting Data . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 625
