
## EXAM 70-462
## Microsoft
## Administering Microsoft SQL Server 2012 Databases

![](img/05f0b38c2e0ae151aa45ed17b07ef887_0_0.png)

Orin Thomas
Peter Ward
Bob Taylor

## Training Kit

## Exam 70-462: Administering Microsoft SQL Server 2012 Databases

| OBJECTIVE | CHAPTER | LESSON |
|---|---|---|
| INSTALL AND CONFIGURE (19 PERCENT) | | |
| Plan installation. | 1 | 1 |
| Install SQL Server and related services. | 1 | 2 |
| Implement a migration strategy. | 4 | 1 |
| Configure additional SQL Server components. | 3 | 1 |
| Manage SQL Server Agent. | 11 | 1 |
| MAINTAIN INSTANCES AND DATABASES (17 PERCENT) | | |
| Manage and configure databases. | 3 | 3 |
| Configure SQL Server instances. | 2 | 1 |
| Implement a SQL Server clustered instance. | 8 | 1 |
| Manage SQL Server instances. | 2 | 2 |
| OPTIMIZE AND TROUBLESHOOT (14 PERCENT) | | |
| Identify and resolve concurrency problems. | 10 | 2 |
| Collect and analyze troubleshooting data. | 9 | 1–6 |
| Audit SQL Server instances. | 6 | 3 |
| MANAGE DATA (20 PERCENT) | | |
| Configure and maintain a back up strategy. | 11 | 2 |
| Restore databases. | 11 | 3 |
| Implement and maintain indexes. | 10 | 1 |
| Import and export data. | 4 | 2 |
| IMPLEMENT SECURITY (18 PERCENT) | | |
| Manage logins and server roles. | 5 | 1 |
| Manage database permissions. | 6 | 1 |
| Manage users and database roles. | 5 | 2 |
| Troubleshoot security. | 6 | 2 |
| IMPLEMENT HIGH AVAILABILITY (12 PERCENT) | | |
| Implement AlwaysOn. | 8 | 2 |
| Implement database mirroring. | 7 | 1 |
| Implement replication. | 7 | 2 |

PUBLISHED BY
Microsoft Press
A Division of Microsoft Corporation
One Microsoft Way
Redmond, Washington 98052-6399

Copyright © 2012 by Orin Thomas (Content); Orin Thomas (Sample Code); Peter Ward (Sample Code); Peter Ward (Content)

All rights reserved. No part of the contents of this book may be reproduced or transmitted in any form or by any means without the written permission of the publisher.

Library of Congress Control Number: 2012938612
ISBN: 978-0-7356-6607-8

Printed and bound in the United States of America.

## First Printing

Microsoft Press books are available through booksellers and distributors worldwide. If you need support related to this book, email Microsoft Press Book Support at mspinput@microsoft.com. Please tell us what you think of this book at http://www.microsoft.com/learning/booksurvey.

Microsoft and the trademarks listed at http://www.microsoft.com/about/legal/en/us/IntellectualProperty/Trademarks/EN-US.aspx are trademarks of the Microsoft group of companies. All other marks are property of their respective owners.

The example companies, organizations, products, domain names, email addresses, logos, people, places, and events depicted herein are fictitious. No association with any real company, organization, product, domain name, email address, logo, person, place, or event is intended or should be inferred.

This book expresses the authors’ views and opinions. The information contained in this book is provided without any express, statutory, or implied warranties. Neither the authors, Microsoft Corporation, nor its resellers, or distributors will be held liable for any damages caused or alleged to be caused either directly or indirectly by this book.

- Acquisitions Editor: Anne Hamilton
- Developmental Editor: Karen Szall
- Project Editor: Karen Sall
- Editorial Production: nSight, Inc.
- Technical Reviewer: Bob Taylor, Technical Review services provided by Content Master, a member of CM Group, Ltd.
- Copyeditor: Kerin Forsyth
- Indexer: Lucie Haskins
- Cover: Twist Creative • Seattle

## Contents

- Introduction xvii
- CHAPTER 1 Planning and Installing SQL Server 2012 1
- CHAPTER 2 Configuring and Managing SQL Server Instances 61
- CHAPTER 3 Configuring SQL Server 2012 Components 105
- CHAPTER 4 Migrating, Importing, and Exporting 153
- CHAPTER 5 SQL Server Logins, Roles, and Users 193
- CHAPTER 6 Securing SQL Server 2012 229
- CHAPTER 7 Mirroring and Replication 279
- CHAPTER 8 Clustering and AlwaysOn 327
- CHAPTER 9 Troubleshooting SQL Server 2012 371
- CHAPTER 10 Indexes and Concurrency 417
- CHAPTER 11 SQL Server Agent, Backup, and Restore 465
- CHAPTER 12 Code Case Studies 523
- Index 567

## Contents

## Introduction

- System Requirements .................... xvii
- Practice Setup Instructions ............ xix
- Using the Companion CD ................. xxiii
- Acknowledgments ........................ xxv
- Errata & Book Support .................. xxv
- We Want to Hear from You ............... xxv
- Stay in Touch .......................... xxv
- Preparing for the Exam ................. xxvii

## Chapter 1 Planning and Installing SQL Server 2012

### Lesson 1: Planning Your Installation

- Evaluating Installation Requirements .................... 2
- Designing the Installation .............................. 7
- Planning Scale Up versus Scale Out Basics ............... 8
- Shrinking and Growing Databases ......................... 9
- Designing the Storage for New Databases ................. 13
- Remembering Capacity Constraints ........................ 15
- Identifying a Standby Database for Reporting ............ 15
- Identifying Windows-Level Security and Service-Level Security ... 15
- Performing a Core Mode Installation ..................... 17
- Benchmarking a Server ................................... 19
- Lesson Summary .......................................... 23
- Lesson Review ........................................... 24

### Lesson 2: Installing SQL Server and Related Services

What do you think of this book? We want to hear from you!
Microsoft is interested in hearing your feedback so we can continually improve our
books and learning resources for you. To participate in a brief online survey, please visit:
microsoft.com/learning/booksurvey

- Configuring an Operating System Disk .... 26
- Installing the SQL Server Database Engine .... 27
- Installing SQL Server 2012 from the Command Prompt .... 33
- Installing SQL Server Integration Services .... 34
- Enabling and Disabling Features .... 36
- Installing SQL Server 2012 by Using a Configuration File .... 39
- Testing Connectivity .... 40
- Lesson Summary .... 52
- Lesson Review .... 53
- Case Scenarios .... 54
- Suggested Practices .... 55
- Answers .... 56

## Chapter 2 Configuring and Managing SQL Server Instances

### Lesson 1: Configuring SQL Server Instances

- Instance-Level Settings .... 62
- Database Configuration and Standardization .... 68
- Distributed Transaction Coordinator .... 71
- Configuring Database Mail .... 72
- Lesson Summary .... 78
- Lesson Review .... 78

### Lesson 2: Managing SQL Server Instances

- Installing Additional Instances .... 80
- Deploying Software Updates and Patch Management .... 84
- Configuring Resource Governor .... 86
- Using WSRM with Multiple Database Engine Instances .... 91
- Cycle SQL Server Error Logs .... 93
- Lesson Summary .... 96
- Lesson Review .... 96
- Case Scenarios .... 98
- Suggested Practices .... 99
- Answers .... 100

## Chapter 3 Configuring SQL Server 2012 Components

### Lesson 1: Configuring Additional SQL Server Components

- Deploying and Configuring Analysis Services ......... 106
- Deploying and Configuring Reporting Services ......... 108
- Deploying and Configuring SharePoint Integration ......... 112
- Configuring SQL Server Integration Services Security ......... 114
- Managing Full-Text Indexing ......... 116
- Configuring FILESTREAM ......... 118
- Configuring FileTables ......... 120
- Lesson Summary ......... 123
- Lesson Review ......... 124

### Lesson 2: Managing and Configuring Databases

- Designing and Managing Filegroups ......... 125
- Configuring and Standardizing Databases ......... 128
- Understanding Contained Databases ......... 128
- Using Data Compression ......... 131
- Encrypting Databases with Transparent Data Encryption ......... 135
- Partitioning Indexes and Tables ......... 137
- Managing Log Files ......... 140
- Using Database Console Commands ......... 141
- Lesson Summary ......... 146
- Lesson Review ......... 146

- Case Scenarios ......... 147
- Suggested Practices ......... 148
- Answers ......... 149

## Chapter 4 Migrating, Importing, and Exporting

### Lesson 1: Migrating to SQL Server 2012

- Upgrading an Instance to SQL Server 2012 ......... 154
- Migrating a Database to a SQL Server 2012 Instance ......... 161
- Copying Databases to Other Servers ......... 164
- Migrating SQL Logins ......... 170
