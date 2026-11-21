
- RET quantifies the relationship complexity of ILF and EIF.

## DET (Data element types)

Following are the points to be noted for DET counting :

- Each DET should be User recognizable. Example in the above given figure we have kept auto increment field (Supplierid) for primary key. Supplierid field from user point of view never exists at all, it's only from software designing aspect, so does not qualify for DET.

- DET should be non-recursive field in ILF. DET should not repeat in the same ILF again, it should be counted only once.

- Count foreign keys as one DET. "Supplierid" does not qualify as DET but its relationship in "supplieraddress" table is counted as DET. So "Supplierid_fk" in supplieraddress table is counted as DET. Same holds true for "Supplieraddressid_fk".

## File Type Reference (FTR)

Following are points to be noted for FTR :

- FTR are files or data referenced by a transaction.

- FTR should be ILF or EIF. So count each ILF or EIF read during process.

- If the EP is maintaining an ILF then count that as FTR. So by default you will always have one FTR in any EP.

## External Input (EI)

Following are points to be noted for EI :

- It's a dynamic elementary process for EI [For definition see "Dynamic and Static Elementary Process"] in which data is received from external application boundary. Example : User Interaction Screens, when data comes from User Interface to Internal Application.

- EI may maintain ILF of the application, but it is not compulsory rule. Example : A calculator application does not maintain any data, but still the screen of calculator will be counted as EI.

- Most of time User Screens will be EI, again no hard and fast rule. Example : An import batch process running from command line does not have screen, but still should be counted as EI as it helps passing data from External Application Boundary to Internal Application Boundary.

## External Inquiry (EQ)

Following are points to be noted for EQ

- It's a dynamic elementary process in which result data is retrieved from one or more ILF or EIF.

- In this EP some input request has to enter the application boundary.

- Output results exits the application boundary.

- EQ does not contain any derived data. Derived data means any complex calculated data. Derived data is not just mere retrieval but are combined with additional formulae to generate results. Derived data is not part of ILF or EIF, they are generated on fly.

- EQ does not update any ILF or EIF.

- EQ activity should be meaningful from user perspective.

- EP is self contained and leaves the business in consistent state.

- DET and processing logic is different from other EQ's.

- Simple reports form good base as EQ

> Note : No hard and fast rules that only simple reports are EQ. Simple view functionality can also be counted as EQ.

## External Output (EO)

Following are points to be noted for EO :

- It's a dynamic elementary process by which derived data crosses from Internal Application Boundary to External Application Boundary.

- EO can update an ILF or EIF.

- Process should be the smallest unit of activity that is meaningful to end user in business.

- EP is self contained and leaves the business in consistent state.

- DET is different from other EO's. So this ensures to us that we do not count EO's twice.

- They have derived data or formulae calculated data.

- Major difference between EO and EQ is that data passes across application boundary. Example: Exporting Accounts transaction to some external file format like XML or some other format. This can be later imported by the external accounting software. Second important difference is in EQ has non-derived data and EO has derived data.

## (A) Can you explain in GSC and VAF in function points?

In GSC (General System Characteristic) there are 14 factors which are rated on 1 to 5 depending on the complexity of the factor. Below are the 14 factors :

- Data communications : How many communication facilities are there to aid in the transfer or exchange of information with the application or system?

- Distributed data processing : How are distributed data and processing functions handled?

- Performance : Did the user require response at times or throughout?

- Heavily used configuration : How heavily used is the current hardware platform where the application will be executed?

- Transaction rate : How frequently are transactions executed; daily, weekly, monthly, etc.?

- On-Line data entry : What percentage of the information is entered On-Line?

- End-user efficiency : Was the application designed for end-user efficiency?

- On-Line update : How many ILF's are updated by On-Line transaction?

- Complex processing : Does the application have extensive logical or mathematical processing?

- Reusability : Was the application developed to meet one or many users needs?

- Installation ease : How difficult is conversion and installation?

- Operational ease : How effective and/or automated are start-up, back up, and recovery procedures?

- Multiple sites : Was the application specifically designed, developed, and supported to be installed at multiple sites for multiple organizations?

- Facilitate change : Was the application specifically designed, developed, and supported to facilitate change?

| Factor | Description | Rating |
| :--- | :--- | :--- |
| Performance | throughput? | 5 |
| Heavily used configuration | How heavily used is the current hardware platform where the application will be executed? | 1 |
| Transaction rate | How frequently are transactions executed, daily, weekly, monthly, etc.? | 5 |
| On-Line data entry | What percentage of the information is entered On-Line? | 5 |
| End-user efficiency | Was the application designed for end-user efficiency? | 1 |
| On-Line update | How many ILF's are updated by On-Line transaction? | 5 |
| Complex processing | Does the application have extensive logical or mathematical processing? | 5 |
| Reusability | Was the application developed to meet one or many user's needs? | 5 |
| Installation ease | How difficult is conversion and installation? | 5 |
| Operational ease | How effective and/or automated are start-up, back up, and recovery procedures? | 5 |
| Multiple sites | Was the application specifically designed, developed, and supported to be installed at multiple sites for multiple organizations? | 5 |
| Facilitate change | Was the application specifically designed, developed, and supported to facilitate change? | 5 |
| GSC | | 1.23 |

Figure 12.13 : GSC rated in estimation sheet

From the GSC we get the VAF i.e. Value added function points by the below formulae.

VAF = 0.65 + ((sum of all GSC factor)/100).

## (I) What are unadjusted function points and how is it calculated?

Unadjusted function points = ILF + EIF + EI + EQ + EO.

Below is the table referred for getting ILF, EIF, EI, EQ and EO.

| EI Rating Table | | | |
|---|---|---|---|
| | Data Elements | | |
| FTR | 1 to 4 | 5 to 15 | > 15 |
| Less than 2 | 3 | 3 | 4 |
| Equal to 2 | 3 | 4 | 6 |
| Greater than 2 | 4 | 6 | 6 |

| EO Rating Table | | | |
|---|---|---|---|
| | Data Elements | | |
| FTR | 1 to 5 | 6 to 19 | > 19 |
| Less than 2 | 4 | 4 | 5 |
| 2 or 3 | 4 | 5 | 7 |
| Greater than 2 | 5 | 7 | 7 |

| EQ Rating Table | | | |
|---|---|---|---|
| | Data Elements | | |
| FTR | 1 to 5 | 6 to 19 | > 19 |
| Less than 2 | 3 | 3 | 4 |
| 2 or 3 | 3 | 4 | 6 |
| Greater than 2 | 4 | 6 | 6 |

| ILF Rating Table | | | |
|---|---|---|---|
| | Data Elements | | |
| RET | 1 to 19 | 20 to 50 | >= 51 |
| 1 | 7 | 7 | 10 |
| 2 to 5 | 7 | 10 | 15 |
| Greater than 6 | 10 | 15 | 15 |

| EIF Rating Table | | | |
|---|---|---|---|
| | Data Elements | | |
| RET | 1 to 19 | 20 to 50 | >= 51 |
| 1 | 5 | 5 | 7 |
| 2 to 5 | 5 | 7 | 10 |
| Greater than 6 | 7 | 10 | 10 |

Figure 12.14 : Rating tables

## (I) Can you explain steps in function points?

- First Count ILF, EIF, EI, EQ, RET, DET, FTR and use the rating tables. After you have counted all the elements you will get the unadjusted function points.

- Put rating values 0 to 5 to all 14 GSC. Adding total of all 14 GSC to come out with total VAF. Formula for VAF = 0.65 + (sum of all GSC factor/100).

- Finally, make the calculation of adjusted function point. Formula: Total function point = VAF * Unadjusted function point.

- Make estimation how many function points you will do per day. This is also called as “Performance factor”.

- On basis of performance factor, you can calculate Man/Days.

## (I) What is the FP per day in your current company?

*Twist : What is your company’s productivity factor ?*

Left to the readers as every company has his own FP per Day.

**Note :** *There is a free PDF provided “How to prepare Software Quotations?” Please do refer Function point chapter.*

## (A) Do you know Use Case points?

In CD we have a complete free PDF tutorial of how to prepare software quotation. It has all the estimation technology that today’s software industry uses.

## (A) What is COCOMO I, COCOMOII and COCOMOIII?

In CD we have a complete free PDF tutorial of how to prepare software quotation. It has all the estimation technology that today’s software industry uses.

## (A) What is SMC approach of estimation?

Look for the PDF in the CD.

## (A) How do you estimate maintenance project and change requests?

Left for the readers to answer.
