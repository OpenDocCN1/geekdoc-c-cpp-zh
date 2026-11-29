an entity called Courses. The domain of an attribute is a set of all possible values from which an attribute can derive its value.

# 2.4 IDENTIFYING KEYS

# 2.4.1 Primary Key and Entity Integrity

An attribute that uniquely identifies one and only one instance of an entity is called a primary key. Sometimes a primary key consists of a combination of attributes. It is referred to as a composite key. The entity integrity rule states that no attribute that is a member of the primary (composite) key may accept a null value.

A FacultyID may serve as a primary key for the Faculty entity, assuming that all faculty members have been assigned a unique FaultyID. However, caution must be exercised when picking an attribute as a primary key. Last Name may not make a good primary key because a department is likely to have more than one person with the same last name. Primary keys for the CSE_DEPT database are shown in Table 2.6.

Primary keys provide a tuple-level addressing mechanism in the relational databases. Once you define an attribute as a primary key for an entity, the DBMS will enforce the uniqueness of the primary key. Inserting a duplicate value for the primary key field will fail.

# 2.4.2 Candidate Key

There can be more than one attribute that uniquely identifies an instance of an entity. These are referred to as candidate keys. Any one of them can serve as a primary key. For example, ID Number as well as Social Security Number may make a suitable primary key. Candidate keys that are not used as primary key are called alternate keys.

# 2.4.3 Foreign Keys and Referential Integrity

Foreign keys are used to create relationships between tables. It is an attribute in one table whose values are required to match those of primary keys in another table. Foreign

| faculty_id | faculty_name | office | phone | college | title | email |
|---|---|---|---|---|---|---|
| A52990 | Black Anderson | MTC-218 | 750-378-9987 | Virginia Tech | Professor | banderson@college.edu |
| A77587 | Debby Angles | MTC-320 | 750-330-2276 | University of Chicago | Associate Professor | dangles@college.edu |
| B66750 | Alice Brown | MTC-257 | 750-330-6650 | University of Florida | Assistant Professor | abrown@college.edu |
| B78880 | Ying Bai | MTC-211 | 750-378-1148 | Florida Atlantic University | Associate Professor | ybai@college.edu |
| B66590 | Satish Bhalla | MTC-214 | 750-378-1061 | University of Notre Dame | Associate Professor | sbhalla@college.edu |
| H99118 | Jeff Jeny | MTC-326 | 750-330-8650 | Ohio State University | Associate Professor | jjeny@college.edu |
| J33486 | Steve Johnson | MTC-118 | 750-330-1116 | Harvard University | Distinguished Professor | sjohnson@college.edu |
| K69880 | Jorney King | MTC-324 | 750-378-1230 | East Florida University | Professor | jking@college.edu |