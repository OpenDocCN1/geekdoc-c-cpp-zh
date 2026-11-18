![](bbox=[0.185, 0.185, 0.685, 0.39])

Now you can run the job and review your SDTM validation results. If we look at a page from the domain compliance report, we might see this:

# SAS Clinical Standards Toolkit 1.3
# XYZ 3.1.2 VALIDATION
# Process Results Table: DM

| Check Id | Check Id | Seq | Source Data | Result Id | Message | Severity | Problem Detected? | Actual Value | Keys |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| SDTM0223 | 1 | 1 | work.CM.CSTMT... | CSTMT00 | No error detected in source data | Info | No | | |
| SDTM0230 | 1 | 1 | work.CM.CSTMT... | CSTMT00 | No error detected in source data | Info | No | | |
| SDTM0221 | 1 | 1 | work.CM.CSTMT... | CSTMT00 | No error detected in source data | Info | No | | |
| SDTM0202 | 1 | 1 | work.CM.CSTMT... | CSTMT00 | No error detected in source data | Info | No | | |
| SDTM0203 | 1 | 1 | work.CM.CSTMT... | CSTMT00 | No error detected in source data | Info | No | | |
| SDTM0101 | 1 | 1 | stdm.DM | CSTMT00 | No error detected in source data | Info | No | | |
| SDTM0100 | 1 | 1 | stdm.DM | CSTMT00 | No error detected in source data | Info | No | | |
| SDTM0201 | 1 | 1 | stdm.DM | CSTMT00 | No error detected in source data | Info | No | | |
| SDTM0202 | 1 | 1 | stdm.DM | CSTMT00 | No error detected in source data | Info | No | | |
| SDTM0203 | 1 | 1 | stdm.DM | CSTMT00 | No error detected in source data | Info | No | | |
| SDTM0203 | 1 | 1 | stdm.DM | CSTMT020 | Character column value not updated | Note | Yes | ARM=Placebo | STUDYID=XYZ123, USUBJID=001... |
| SDTM0203 | 1 | 2 | stdm.DM | CSTMT020 | Character column value not updated | Note | Yes | ARM=Armadillo HC 20 MG | USUBJID=001... |
| SDTM0203 | 1 | 3 | stdm.DM | CSTMT020 | Character column value not updated | Note | Yes | ARM=Armadillo HC 10 MG | USUBJID=001... |
| SDTM0203 | 1 | 4 | stdm.DM | CSTMT020 | Character column value not updated | Note | Yes | ARM=Placebo | STUDYID=XYZ123... |
| SDTM0203 | 1 | 5 | stdm.DM | CSTMT020 | Character column value not updated | Note | Yes | ARM=Armadillo HC 20 MG | STUDYID=XYZ123... |
| SDTM0203 | 1 | 6 | stdm.DM | CSTMT020 | Character column value not updated | Note | Yes | ARM=Placebo | STUDYID=XYZ123... |
| SDTM0203 | 1 | 7 | stdm.DM | CSTMT020 | Character column value not updated | Note | Yes | ARM=Armadillo HC 20 MG | USUBJID=001... |