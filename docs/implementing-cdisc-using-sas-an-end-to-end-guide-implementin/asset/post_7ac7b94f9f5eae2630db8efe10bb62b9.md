
## Implementing CDISC Using SAS®

### An End-to-End Guide

![](img/0b98b043edf642004ee0a0c6df35e2b6_0_0.png)

Chris Holland and Jack Shostak

![](img/0b98b043edf642004ee0a0c6df35e2b6_1_0.png)

The correct bibliographic citation for this manual is as follows: Holland, Chris and Jack Shostak. 2012. Implementing CDISC Using SAS®: An End-to-End Guide. Cary, NC: SAS Institute Inc.

Implementing CDISC Using SAS®: An End-to-End Guide

Copyright © 2012, SAS Institute Inc., Cary, NC, USA

ISBN 978-1-60764-888-8 (electronic book) ISBN 978-1-61290-165-7

All rights reserved. Produced in the United States of America.

For a hard copy book: No part of this publication may be reproduced, stored in a retrieval system, or transmitted, in any form or by any means, electronic, mechanical, photocopying, or otherwise, without the prior written permission of the publisher, SAS Institute Inc.

For a web download or e-book: Your use of this publication shall be governed by the terms established by the vendor at the time you acquire this publication.

The scanning, uploading, and distribution of this book via the Internet or any other means without the permission of the publisher is illegal and punishable by law. Please purchase only authorized electronic editions and do not participate in or encourage electronic piracy of copyrighted materials. Your support of others' rights is appreciated.

U.S. Government Restricted Rights Notice: Use, duplication, or disclosure of this software and related documentation by the U.S. government is subject to the Agreement with SAS Institute and the restrictions set forth in FAR 52.227-19, Commercial Computer Software-Restricted Rights (June 1987).

SAS Institute Inc., SAS Campus Drive, Cary, North Carolina 27513-2414

1st printing, December 2012

SAS provides a complete selection of books and electronic products to help customers use SAS® software to its fullest potential. For more information about our e-books, e-learning products, CDs, and hard-copy books, visit support.sas.com/bookstore or call 1-800-727-3228.

SAS® and all other SAS Institute Inc. product or service names are registered trademarks or trademarks of SAS Institute Inc. in the USA and other countries. ® indicates USA registration.

Other brand and product names are registered trademarks or trademarks of their respective companies.

## Dedication

Jack would like to dedicate this book to Linda, Chloe, and Alex for their continued patience with his writing hobby, his good friends in the CDISC community, and the fine folks at the Duke Clinical Research Institute that humor him on a daily basis. Thanks everyone.

Chris would like to dedicate this book to his wife and children: Kelly, Liam, Charlotte, and Luke for the joy they bring and smiles they invoke by simply being who they are. He would also like to acknowledge all of the dedicated CDISC volunteers who continue to work hard to develop and improve clinical trial data standards.

## Contents

- About This Book .................................................... xi
- About The Authors.................................................... xvii
- Acknowledgments .................................................... xix

- Chapter 1: Implementation Strategies ........................ 1
  - Why “CDISC It”?........................................................ 1
  - Which Models to Use and Where ................................ 4
  - Starting with the Clinical Data Acquisition Standards Harmonization (CDASH) Standard .................................................... 5
  - Implementation Plans and the Need for Governance ........ 5
  - SDTM Considerations ................................................ 6
  - ADaM Considerations ................................................ 8
  - Chapter Summary ...................................................... 11

- Chapter 2: SDTM Metadata and Define.xml for Base SAS Implementation 13
  - SDTM Metadata ........................................................ 14
  - Table of Contents Metadata ...................................... 15
  - Variable-Level Metadata ......................................... 16
  - Codelist Metadata ................................................... 19
  - Value-Level Metadata .............................................. 22
  - Computational Method Metadata ............................... 24
  - Building define.xml.................................................. 25
  - Define File Header Metadata ................................... 26
  - Define File Creation SAS Program ............................ 26
  - Chapter Summary ...................................................... 27

- Chapter 3: Implementing the CDISC SDTM with Base SAS ...... 29
  - Base SAS Macros and Tools for SDTM Conversions ......... 30
  - Creating an SDTM Codelist SAS Format Catalog ............ 31
  - Creating an Empty SDTM Domain Dataset ........................32
  - Creating an SDTM --DTC Date Variable ........................35
  - Creating an SDTM Study Day Variable ........................36
  - Sorting the Final SDTM Domain Dataset ........................37
  - Building SDTM Datasets....................................38
  - Building the Special-Purpose DM and SUPPPD Domains ...........38
  - Building the LB Findings Domain ........................42
  - Creating a Custom XP Findings Domain ........................45
  - Building the AE Events Domain ........................47
  - Building the EX Exposure Interventions Domain ..............49
  - Building Trial Design Model (TDM) Domains...................51
  - Chapter Summary ....................................55

- Chapter 4: Implementing CDISC SDTM with the SAS Clinical Standards Toolkit and Base SAS....................57
  - SAS Clinical Standards Toolkit Background...................57
  - Clinical Standards Setup for Study XYZ123 ...................58
  - Building SDTM Datasets....................................61
  - Base SAS Macros and Tools for SDTM Conversions..............61
  - Building the Special-Purpose DM and SUPPPD Domains..........63
  - Building define.xml.....................................66
  - Chapter Summary ....................................71

- Chapter 5: Implementing the CDISC SDTM with SAS Clinical Data Integration....................73
  - SAS Clinical Data Integration Introduction..................74
  - SAS Clinical Data Integration Metadata .....................74
  - Classifications of SAS Clinical Data Integration Metadata...74
  - Setup of SAS Clinical Data Integration Metadata ............75
  - SAS Clinical Data Integration Study Setup ..................78
  - Define the Clinical Study and Subfolders ...................79
  - Register Source Datasets and Define Target SDTM Datasets....82
  - Setting SAS Clinical Data Integration Defaults .............87
  - Creating SDTM Domains ..................................89
  - Creating the Special-Purpose DM and SUPPPD Domain ..........89
  - Creating the AE (Adverse Events) Events Domain .............97
  - Creating the XP Pain Scale Customized Findings Domain.......99
  - Creating the EX Exposure Interventions Domain .............100
  - Creating the LB Laboratory Findings Domain ...............100
  - Creating the Trial Design Model Domains....................................................................101
  - Using Customized Code in SDTM Production....................................................................101
  - Templating Your SDTM Conversion Jobs for Reuse............................................................102
  - Using SAS Clinical Data Integration to Create define.xml....................................................103
  - Chapter Summary........................................................................................................106

- Chapter 6: ADaM Metadata and ADaM Define.xml............................................................107
  - Metadata Spreadsheets..................................................................................................108
  - Variable Metadata in ADaM............................................................................................108
  - Analysis Parameter Value-Level Metadata..........................................................................109
  - Analysis Results Metadata..............................................................................................110
  - Building define.xml......................................................................................................113
  - Define.xml Navigation and Rendering................................................................................113
  - Chapter Summary........................................................................................................116

- Chapter 7: Implementing ADaM......................................................................................117
  - ADaM Tools..............................................................................................................118
  - ISO 8601 Date and DateTime Conversions..........................................................................118
  - Merging In Supplemental Qualifiers..................................................................................120
  - ADSL – The Subject-Level Dataset....................................................................................125
  - The ADaM Basic Data Structure (BDS).............................................................................128
  - ADAE – Adverse Event Analysis Datasets............................................................................131
  - ADTTE – The Time-to-Event Analysis Dataset......................................................................133
  - Chapter Summary........................................................................................................136

- Chapter 8: SDTM Validation..........................................................................................139
  - SAS Clinical Standards Toolkit......................................................................................140
  - SAS Clinical Standards Toolkit Setup..............................................................................140
  - SAS Clinical Standards Toolkit Validation Program..............................................................142
  - SAS Clinical Data Integration........................................................................................146
  - OpenCDISC Validator....................................................................................................150
  - Installing OpenCDISC Validator......................................................................................151
  - Running OpenCDISC Validator (Graphical User Interface).......................................................151
  - Evaluating the Report File and Report Results....................................................................152
  - Modifying the Configuration Files....................................................................................156
  - Running OpenCDISC Validator in Command Line Mode..............................................................158
  - Chapter Summary........................................................................................................162
