Note: This chapter does not cover the SAS Scalable Performance Data Engine (SAS SPD Engine). For details about using the SAS SPD Engine to improve performance, see the SAS documentation.

# Objectives

In this chapter, you learn to

+   - apply techniques that enable you to avoid unnecessary sorts
+   - calculate and allocate sort resources
+   - use strategies for sorting large data sets
+   - eliminate duplicate observations efficiently.

# Prerequisites

Before beginning this chapter, you should complete the following chapters:

+   - Part 1: SQL Processing with SAS
+     - "Performing Queries Using PROC SQL" on page 4
+     - "Performing Advanced Queries Using PROC SQL" on page 29
+     - "Combining Tables Horizontally Using PROC SQL" on page 86
+     - "Combining Tables Vertically Using PROC SQL" on page 132
+     - "Creating and Managing Tables Using PROC SQL" on page 175
+     - "Creating and Managing Indexes Using PROC SQL" on page 238
+     - "Creating and Managing Views Using PROC SQL" on page 260
+     - "Managing Processing Using PROC SQL" on page 278
+   - Part 3: Advanced SAS Programming Techniques
+     - "Creating Samples and Indexes" on page 470
+     - "Combining Data Vertically" on page 502
+     - "Combining Data Horizontally" on page 534
+     - "Using Lookup Tables to Match Data" on page 580
+     - "Formatting Data" on page 626
+     - "Modifying SAS Data Sets and Tracking Changes" on page 656
+   - Part 4: Optimizing SAS Programs
+     - "Introduction to Efficient SAS Programming" on page 701
+     - "Controlling Memory Usage" on page 711
+     - "Controlling Data Storage Space" on page 730
+     - "Using Best Practices" on page 766