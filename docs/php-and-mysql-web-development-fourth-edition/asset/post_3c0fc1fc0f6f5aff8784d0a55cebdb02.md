
CREATE INDEX statement, 138, 328, 955-956

CREATE privilege, 715

CREATE PROCEDURE statement, 292, 953-955

CREATE ROUTINE privilege, 715, 980

CREATE SERVER statement, 956-957

CREATE TABLE statement, 37, 42, 49, 53, 122, 135, 139, 217-218, 592, 680, 967

CREATE TABLESPACE statement, 680

CREATE TEMPORARY TABLES privilege, 715

CREATE TRIGGER statement, 297, 968-969

CREATE USER privilege, 713

CREATE USER statement, 631, 969

CREATE VIEW privilege, 715, 980

CREATE VIEW statement, 969

--create-options option (mysqldump utility), 1106

Created_tmp_disk_tables status variable, 925

Created_tmp_files status variable, 925

Created_tmp_tables status variable, 925

creating
- databases, 113
- foreign keys, 187-192
- indexes, 137-141
- tables, 122-135
- temporary tables, 126-127

cron utility, 658

CROSS JOIN keyword, 1001

cross joins, 152

CROSSES() function, 883

CRYPT() function, 722

crypt() system call, 873

CSV storage engine, 121

CSV tables, database directory files for, 592

CURDATE() function, 71, 854

current database, 34

CURRENT_DATE() function, 854

CURRENT_TIME() function, 854

CURRENT_TIMESTAMP constant, 245

CURRENT_TIMESTAMP() function, 245, 854

CURRENT_USER() function, 884

cursor statements, 1033

CURTIME() function, 854

Customizing output with MySQL programming, 342

## D

\d command (mysql client program), 1066

\d option
- myisamchk utility, 1053
- mysqldump utility, 1109
- mysqlimport client program, 1117

-D option
- mysql client program, 1062
- mysqlbinlog utility, 1077

data directory, 581
- accessing, 701-702
- initializing, 787-788
- location of, 586
- locking down, 702-706
- for multiple servers, 686
- permissions
  - editing, 703-706
  - viewing, 702-703
- relocation of contents, 602
- database relocation, 604-606
  - entire data directory
    - relocation, 604
  - InnoDB shared tablespace relocation, 606
  - methods of relocation, 602-603
  - precautions for, 603
  - state and log file relocation, 607
  - table relocation, 606
  - verifying, 603-604
- structure of, 587-588
  - access control, 588-589
  - database directories, 590

database naming conventions, 593-596
- performance, effect on, 597-599
- status and log files, 599-602
- tables, file operations for, 592-593
- tables, file size constraints, 596-597
- tables, storage engines for, 590-592
- views and triggers, 592

DATA DIRECTORY partition option, 966

DATA DIRECTORY table option, 962

--data-file-length option (myisamchk utility), 1053

data format options
- mysqldump utility, 1112
- mysqlimport client program, 1118

data quoting, placeholders for (PHP API), 548-550. See also quoting

data recovery. See recovery procedures

data source formats in DBI API for Perl, 440

data source name (DSN), 532. Web:1210

data types, 203
- in C API, Web:1123
  - accessor macros, Web:1135
  - non-scalar data types, Web:1124-Web:1135
  - scalar data types, Web:1123-Web:1124
- changing, 142
- date and time data types
  - ambiguous year values, 249-250
  - attributes of, 247-248
  - DATE, TIME, and DATETIME data types, 38, 243-244
    - explained, 242-243, 809-811
    - input formats, 248-249
    - list of, 216
  - TIMESTAMP data type, 244-247
  - YEAR data type, 247
- explained, 214-216
- numeric data types
  - approximate-value numeric data types, 222-223, 801-802
    - attributes of, 223-225
  - BIT data type, 223, 803
  - exact-value numeric data types, 221-222, 799-801
    - explained, 219-220, 799
  - INT data type, 52
  - list of, 215
  - selecting among, 225-226
  - query optimization and, 314, 322, 326
  - selecting among, 280-287
- spatial data types
  - explained, 250-252, 811-812
  - list of, 216
  - specifying in table definitions, 217-218
- string data types
  - attributes of, 237-240
  - BINARY and VARBINARY data types, 229-230
  - binary strings, 805-806
  - BLOB and TEXT data types, 230-231
  - CHAR and VARCHAR data types, 38, 228-229
  - ENUM and SET data types, 50, 231, 237, 809
  - explained, 226-228, 803-805
  - list of, 215
  - national binary strings, 807-808
  - selecting among, 240-241
  - type conversion, 272-276
    - date and time values, 276
    - testing/forcing, 277-280
- data validation, 342
- data values, 203
  - Boolean values, 213
  - date and time values, 213
  - handling invalid values, 252-254
  - NULL values, 214
  - numeric values, 203-204
  - spatial values, 213
  - string values, 204-207
    - binary versus non-binary strings, 207-211
    - character sets and collations, 207, 211-213
    - escape sequences, 205-206

data-loading operations, query optimization in, 326-329

database browser, developing for Web, 513-517

database directories, 113, 590

DATABASE keyword, 938

database maintenance, administrator responsibilities for, 582-583

database management systems
- advantages of, 13-16
- porting to MySQL, 4

--database option, 766
- mysql client program, 1062
- mysqlbinlog utility, 1077

database privileges, list of, 715-716

DATABASE() function, 885

database-handle attributes
- DBI API for Perl, Web:1198-Web:1201
- PDO constants, Web:1223

database-handle methods (DBI API for Perl), Web:1185-Web:1191

database-level privileges, 639

databases
- altering, 114
- backups, 746
- copying between servers, 755-756
- creating, 33-34, 113
- DBI API for Perl, 347-349
- default database setting, 34
- specifying in mysql client program, 1059
- dropping, 114
- importance of security for, 700
- locking for read-only access, 743
- metadata, 144
  - command line, 149-150
  - INFORMATION_SCHEMA
    - database, 147-149
    - SHOW statements, 145-146
- moving tables between, 144
- naming conventions, 26, 593-596
- preventive maintenance, 737
- recovery, 764
- replicating, 604-606
- replication, 768-770
  - backups with slave server, 774-775
  - binary logging formats, 773
  - establishing master-slave relationship, 770-773
- sample database, 17
- selecting, 112
- terminology, 21
  - client/server architecture, 24-25
  - query language terminology, 22
  - structural terminology, 21-22

DATABASES keyword, 938

--databases option, 750, 759
- mysqlcheck client program, 1080
- mysqldump utility, 1107

--datadir option, 586
- mysql, 1085
- mysql_safe shell script, 1102
- mysql_install_db shell script, 1072

datadir system variable, 586, 892

data_sources() method (DBI class), Web:1185

date and time data types
- ambiguous year values, 249-250
- attributes of, 247-248
- DATE, TIME, and DATETIME data types, 38, 243-244
  - explained, 242-243, 809-811
  - input formats, 248-249
  - list of, 216
- TIMESTAMP data type, 244-247
- YEAR data type, 247

date and time functions, 852-867

date and time values, 213
- in query results, 70-73
- subtracting, 72
- type conversion, 276

DATE data type, 38, 243-244, 809

DATE() function, 854

DATE_ADD() function, 72, 279, 854

date_format system variable, 892

DATE_FORMAT() function, 213, 856

DATE_SUB() function, 72, 857

DATEDIFF() function, 858

DATETIME data type, 243-244, 810

datetime_format system variable, 893

DAY() function, 858

DAYNAME() function, 858

DAYOFMONTH() function, 71, 858

DAYOFWEEK() function, 858

DAYOFYEAR() function, 90, 859

db grant table, 710

Db value (scope column contents), 721

DBD (database driver) level (DBI API for Perl), 347

DBI (database interface) level (DBI API for Perl), 347

DBI API for Perl, 346-349, Web:1177-Web:1178
- attributes, Web:1198
  - database-handle attributes, Web:1198-Web:1201
  - dynamic attributes, Web:1205
  - general handle attributes, Web:1199-Web:1200
  - statement-handle attributes, Web:1201-Web:1205
- comments, 439
- connection parameters, 439, 464-468
- counting rows fetched, 452
- data source formats, 440
- DBI scripts, Web:1178
- debugging, 468
  - with print statements, 468-469
  - with tracing, 469-471
- environment variables, Web:1205
- error handling, 443-446
- evaluating, 350-357
- fetching complete result sets, 454-456
- fetching single-row results, 452-453
- functions, Web:1197-Web:1198
- installing
  - on Unix, 789-790
  - on Windows, 796
- methods, Web:1178-Web:1180
  - administrative methods, Web:1196-Web:1197
  - class methods, Web:1180-Web:1185
  - database-handle methods, Web:1185-Web:1191
  - general handle methods, Web:1195-Web:1196
  - statement-handle methods, Web:1191-Web:1195
- NULL values, 442, 456-457
- parameter binding, 463
- placeholders, 460-463
- prepared statements, 462
- quoting special characters, 457-460
- result set metadata, 471-475
- row modification statements, 446-447
- row-fetching methods, 448-452
- sample script, 437-442
- SELECT statements in, 441
- software requirements, 435
- statement terminators, 441
- transactions in, 475-477
- U.S. Historical League example
  - finding common interests, 496-497, 521-525
  - generating directory, 478-484
  - generating HTML-formatted directory, 497-500
  - sending renewal notices, 484-490
  - updating member entries, 490-496
- undef values in placeholder arguments, 463
- use statements, 439
- variable names, 437, Web:1178
- variables, declaring, 439
