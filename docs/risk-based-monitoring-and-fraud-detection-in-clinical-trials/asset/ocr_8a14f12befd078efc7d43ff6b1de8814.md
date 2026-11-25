# Figure 6.13 Examples of Varying Review Flags and Row Marker Colors

| Study Identifier | Domain Abbreviation | Unique Subject Identifier | Subject Identifier for... | Subject Reference Start Date/Time | Subject Reference End Date/Time | Study Site Identifier |
|---|---|---|---|---|---|---|
| 580 | NCCIHA4H | DM | 321077 | 321077 | 1899-06-17T15:00:00 | 1899-06-17T16:00:00 | 32 |
| 581 | NCCIHA4H | DM | 321038 | 321038 | 1899-07-07T12:50:00 | 1899-07-07T13:50:00 | 32 |
| 582 | NCCIHA4H | DM | 321039 | 321039 | 1899-07-07T07:45:00 | 1899-07-07T13:00:00 | 32 |
| 583 | NCCIHA4H | DM | 321040 | 321040 | 1899-07-27T12:25:00 | 1899-08-01T21:00:00 | 32 |
| 584 | NCCIHA4H | DM | 321041 | 321041 | 1899-07-27T11:55:00 | 1899-08-17T12:00:00 | 32 |
| 585 | NCCIHA4H | DM | 321042 | 321042 | 1899-08-02T11:50:00 | 1899-08-02T12:00:00 | 32 |
| 586 | NCCIHA4H | DM | 321043 | 321043 | 1899-08-07T13:30:00 | 1899-08-17T16:00:00 | 32 |
| 587 | NCCIHA4H | DM | 321044 | 321044 | 1899-08-07T12:55:00 | 1899-08-17T15:00:00 | 32 |
| 588 | NCCIHA4H | DM | 321045 | 321045 | 1899-08-17T12:55:00 | 1899-08-17T15:00:00 | 32 |

These filled-circle markers make it easy to identify rows with New or Modified data, or those records that are Non-Unique to streamline review. Scroll down to row 580 to view examples of the other review flags (Figure 6.13 on page 223). Notice the records with red markers, which indicate rows that have one or more variables with modifications since the last snapshot. The variables with modifications, here only Subject Reference End Date/Time (DM.REFENDTC), have their cells highlighted in red. While the red color indicates variables that have changes associated with them, it does not describe the actual modification. The filled-circle marker has been replaced by an asterisk to indicate a row that has record-level notes associated with it. Record-level notes are often system-generated to describe a duplication, or, in this case, modifications to the variables within the record. Select the three rows with red markers and click View Record-Level Notes. A data table of notes (one per subject per modified variable) tells us that the reference end dates were missing in the previous snapshot, most likely because the patients were still ongoing in the trial (Figure 6.14 on page 223). In this way, the analyst can view changes to a record across multiple snapshots. Note that red markers are always asterisks, since there will always be at least one note present to describe a modification. To view all record-level notes for this domain, click View Domain Notes.

# Figure 6.14 Record-Level Notes for Patients with a Data Modification

| Unique Subject Identifier | Study Number | Age | First/Last name of patient | Note | Date of Note |
|---|---|---|---|---|---|
| 321044 | Nondisplay Early Snapshot | STUDY01 US/820 | NCCI4H-321044 | Value change in Subject Reference End Date/Time (FEFTDTC) from Missing to 1899-08-17T16:00:00 | 12Jan2014:15:50:27 |
| 321045 | Nondisplay Early Snapshot | STUDY01 US/820 | NCCI4H-321045 | Value change in Subject Reference End Date/Time (FEFTDTC) from Missing to 1899-08-17T15:00:00 | 12Jan2014:15:50:27 |
| 321046 | Nondisplay Early Snapshot | STUDY01 US/820 | NCCI4H-321046 | Value change in Subject Reference End Date/Time (FEFTDTC) from Missing to 1899-08-17T16:00:00 | 12Jan2014:15:50:27 |

While most record level notes are system-generated, the user is free to create their own record-level notes to describe unusual features in the data. For example, go to row 289 to identify the patient that is 108 years old. Select the row and click Add Record-Level Notes to add a note to indicate that this subject is an outlier in terms of their age (Figure 6.15 on page 224). This changes the green filled-circle marker to an asterisk to indicate that there is now a note available for this record (Figure 6.16 on page 224). Note that if multiple rows are selected when creating a note, an identical separate note is created for each record. In the Domain Viewer, the Add Notes and View Notes drill downs will create and view subject-level notes, respectively, when rows of a data table are selected. When no rows are selected, notes are created or viewed at the