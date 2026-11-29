# Examining the Data File

If you run the preceding code in the simulator, you can easily inspect the SQLite file that Core Data creates. Navigate to the simulator folder (~/Library/Application Support/iPhone Simulator/Applications, where Firmware is the current firmware release; for example, 7.0) and then into the folder for the application itself.

Stored in the Documents folder (depending on the URL used to create the persistent store), an SQLite file contains the database representation you’ve created. The command-line sqlite3 utility enables you to inspect the contents by performing a .dump operation:

```
$ sqlite3 Person.sqlite
SQLite version 3.7.13 2012-07-17 17:46:21
Enter ".help" for instructions
Enter SQL statements terminated with a ";"
sqlite> .dump
PRAGMA foreign_keys=OFF;
BEGIN TRANSACTION;
CREATE TABLE Z_PERSON ( Z_PK INTEGER PRIMARY KEY, Z_ENT INTEGER, Z_OPT INTEGER,
ZNAMELADDRESS VARCHAR, ZZONDER VARCHAR, ZGIVENNAMES VARCHAR, ZMIDDLEINITIAL VARCHAR,
ZOCCUPATION VARCHAR, ZSECTION VARCHAR, ZSURNAME VARCHAR );
INSERT INTO "Z_PERSON" VALUES(1,1,1,'Christopher','Robinson','frobinson@fooamail.com','','male','Christop
her','L','Home','care aides','C','Robinson','Christopher');
INSERT INTO "Z_PERSON" VALUES(2,1,1,'Nicholas','JuaanGrant@spambob.com','','male','Nicholas','J',
'Steadicam operator','','N','Grant','');
INSERT INTO "Z_PERSON" VALUES(3,1,1,'Joseph','Treeces@spambob.
com','','male','Joseph','J','','She machine operator','J','','Treeces');
INSERT INTO "Z_PERSON" VALUES(4,1,1,'Helen','Shaffer@dodgt.
com','','female','Helen','E','','Coin vending and amusement machine servicer','','','Shaffer');
CREATE TABLE Z_METADATA (Z_ENT INTEGER PRIMARY KEY, Z_NAME VARCHAR, Z_SUPER INTEGER,
Z_MAX INTEGER);
INSERT INTO "Z_PRIMARYKEY" VALUES(1,'Person',0,3000);
CREATE TABLE Z_METADATA (Z_VERSION INTEGER PRIMARY KEY, Z_UUID VARCHAR(255), Z_PLIST
BLOB);
INSERT INTO "Z_METADATA" VALUES(1,'5B5B282B-1464-4CBB-BCBA-
92778817A04','X6720C669374303D601020304050607090A0B0D0F501B8A53574F72654D68646
56C6657273696E6849656678476696696572735101484530505723697347656836547261605776
726565657273696E6850194853537467625646D6465C566572369684817681365753845353746
F7265547970655F10125F85314574656616375756D4056576565C5F102C52048533746F7265466565C
5665723696E68461736865365657273696845A1015019D1A0B0C565650572369684F102D0261538
54795061A6D904848BC3DFEC486199DCD1540A071C87F899EA565351469746551321003081536
5672793868899BC6C59F0F200000000000101000000000010000000000000000000000000000
0004F');
COMMIT;
sqlite3> .quit
```