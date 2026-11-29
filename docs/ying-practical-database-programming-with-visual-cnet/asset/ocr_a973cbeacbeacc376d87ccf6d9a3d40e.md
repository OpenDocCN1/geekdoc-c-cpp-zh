```
Create or Replace PROCEDURE
(Inname IN VARCHAR2,
 Inssn IN VARCHAR2,
 Inphone IN VARCHAR2,
 Incollege IN VARCHAR2,
 Intitle IN VARCHAR2,
 Inrank IN VARCHAR2,
 Insalary IN VARCHAR2) AS
BEGIN
UPDATE Faculty
SET faculty_ssn=Inssn, office_phone=Inphone, collegeInCollege,
    title=Intitle, email=Inemail
WHERE faculty_name=Inname;
end;
/

exec Faculty_Pack ...
```

Figure 7.39 Codes to run the data updating stored procedure.

| FNAME | SSN | FACULTY_NAME | SSN2 | PHONE | COLLEGE | TITLE | EMAIL |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| E80500 | Sabina Dhab | MTC-214 | 750-763-1085 | University of Notre Dame | Associate Professor | sthab@college.edu |
| K50000 | Jenny King | MTC-214 | 750-763-1228 | Dale Florida University | Professor | jking@college.edu |
| A29000 | Black Anderson | MTC-218 | 750-763-9887 | Virginia Tech | Professor | landerson@college.edu |
| H90119 | Art Henry | MTC-218 | 750-763-6895 | Ohio State University | Associate Professor | ahenry@college.edu |
| M00554 | Mabel Glas | MTC-118 | 750-763-7788 | University of Chicago | Associate Professor | mglas@college.edu |
| A77607 | Debby Angles | MTC-220 | 750-763-2278 | University of Chicago | Associate Professor | dangles@college.edu |
| B78000 | Peter Dee | MTC-228 | 750-763-1222 | University of Maine | Distinguished Professor | pdee@college.edu |
| B86700 | Aldo Brown | MTC-207 | 750-763-6850 | University of Florida | Assistant Professor | abrown@college.edu |
| J20460 | Steve Johnson | MTC-118 | 750-763-4118 | Harvard University | Distinguished Professor | sjohnson@college.edu |

Figure 7.40 Updated Faculty table.