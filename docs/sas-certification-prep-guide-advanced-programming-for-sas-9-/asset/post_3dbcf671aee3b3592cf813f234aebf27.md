
## Documenting and Removing Integrity Constraints

You can view information about the integrity constraints on a data set using the CONTENTS statement in the DATASETS procedure. If you want to remove integrity constraints from a file, you use the IC DELETE statement.

## Initiating and Terminating Audit Trails

An audit trail is an optional SAS file that logs modifications to a SAS table. You initiate an audit trail using the DATASETS procedure with the AUDIT and INITIATE statements. You also suspend, resume, and terminate audit trails using the DATASETS procedure. Once there is data in the audit trail file, you can read it with the TYPE= data set option.

## Controlling Data in the Audit Trail

The audit trail file can contain three types of variables:

- data set variables that store copies of the columns in the audited SAS data file
- audit trail variables that automatically store information about data modifications
- user variables that store user-entered information.

You can use the LOG statement to control which types of records are written to an audit trail file.

## Initiating Generation Data Sets

Each generation of a generation data set is stored as part of a generation group. A new generation is created each time the file is replaced. Each generation in a generation group has the same root member name, but each has a different version number. You initiate generation data sets by using the GENMAX= option to specify the number of generation data sets to keep.

## Processing Generation Data Sets

To select a particular generation to process, you use the GENNUM= option. GENNUM= is an input/update data set option that identifies which generation to open. The GENNUM can be a relative or absolute reference to a generation within a generation group. You can rename or delete generations using the CHANGE and DELETE statements in a PROC DATASETS step.

## Syntax

## Modifying All Observations in a SAS Data Set

```sas
DATA SAS-data-set;
   MODIFY SAS-data-set;
      existing-variable = expression;
RUN;
```

## Modifying a Master Data Set Using the BY Statement

```sas
MODIFY master-data-set transaction-data-set
   <UPDATEMODE=MISSINGCHECK | NOMISSINGCHECK>;
   BY key-variable;
```

## Modifying a Master Data Set Using a Transaction Data Set and an Index

```sas
MODIFY master-data-set KEY=index <UNIQUE>;
```

## Controlling the Update Process

```sas
OUTPUT;
REPLACE;
REMOVE;
```

## Using PROC DATASETS to Create Integrity Constraints, Generation Data Sets, and Audit Trails

```sas
PROC DATASETS <LIB=libref> <NOLIST>;
IC CREATE <constraint-name>=<constraint-type
MESSAGE='Error Message'>;
IC DELETE constraint-name;
MODIFY SAS-data-set (GENMAX=n);
AUDIT SAS-data-file <password>;
INITIATE;
<LOG=<audit-settings>>;
<USER_VAR.VARIABLE-name=$<length><LABEL='variable-label'>;
SUSPEND | RESUME | TERMINATE;
CONTENTS data=SAS-data-set;
QUIT;
```

## Using _IORC_ with %SYSRC

```sas
IF _IORC_=%SYSRC(mnemonic) THEN...
```

## Specifying an Audit Trail File

```sas
(TYPE=AUDIT)
```

## Using PROC DATASETS to Rename or Delete Generation Data Sets

```sas
PROC DATASETS LIB=SAS-library <NOLIST>;
CHANGE SAS-data-set<(GENNUM=n)>=new-data-set-name;
DELETE SAS-data-set<(GENNUM=n| HIST | ALL)>;
QUIT;
```

## Sample Programs

## Modifying a Data Set Using the MODIFY Statement with a BY Statement and with the KEY= Option

```sas
data capacity;
modify capacity sasuser.newrtnum;
by flightid;
run;
data cargo99;
set sasuser.newcgmn (rename =
capcargo = newCapCargo
cargowgt = newCargoWgt
cargorev = newCargoRev);
modify cargo99 key=flightdate;
capcargo = newcapcargo;
cargowgt = newcargowgt;
cargorev = newcargorev;
run;
```

## Placing Integrity Constraints on Data

```sas
proc datasets nolist;
modify capinfo;
ic create PKIDInfo=primary key(routeid)
message='You must supply a Route ID Number';
ic create Class1=check(where:(caplist<capbusiness or capbusiness))
message='Caplist must be less than CapBusiness';
quit;
```

## Initiating an Audit Trail

```sas
proc datasets nolist;
audit capinfo;
initiate;
quit;
```

## Initiating Generation Data Sets

```sas
proc datasets nolist;
modify cargorev (genmax=4);
quit;
```

## Points to Remember

- The MODIFY statement in a DATA step is used to make updates to a SAS data set in place. The descriptor portion of the SAS data set cannot be changed.
- Integrity constraints are enforced only when modifications are made to the data. If the data set is replaced, integrity constraints are lost.
- Audit trail files track changes made to data sets *in place* with
  - the MODIFY statement in the DATA step
  - the UPDATE, INSERT, or DELETE statement in PROC SQL.
- Generation data sets are used to track changes that are made when a data set is replaced by
  - using the SET, MERGE, or UPDATE statements in the DATA step
  - sorting data in place with PROC SORT
  - using the CREATE TABLE statement in PROC SQL.

## Quiz

Select the best answer for each question. After completing the quiz, check your answers using the answer key in the appendix.

1. Which type of integrity constraint would you place on the variable StoreID to ensure that there are no missing values and that there are no duplicate values?

- a. UNIQUE
- b. CHECK
- c. PRIMARY KEY
- d. NOT NULL

2. Which code creates an audit trail on the SAS data set Reports.Quarter1?

- a. proc datasets nolist;
  audit quarter1;
  initiate;
  quit;
- b. proc datasets lib=reports nolist;
  audit initiate reports.quarter1;
  quit;
- c. proc datasets lib=reports nolist;
  initiate audit quarter1;
  quit;
- d. proc datasets lib=reports nolist;
  audit quarter1;
  initiate;
  quit;

3. Which DATA step uses the transaction data set Records.Overnight to update the master data set Records.Snowfall by AccumAmt?

- a. data records.snowfall;
  modify records.snowfall records.overnight
  key=accumamt;
  run;
- b. data records.snowfall;
  modify records.overnight records.snowfall;
  by accumamt;
  run;
- c. data records.snowfall;
  modify records.snowfall records.overnight;
  by accumamt;
  run;
- d. data records.snowfall;
  modify records.snowfall records.overnight;
  update accumamt;
  run;

4. The automatic variable __IORC__ is created when you use the MODIFY statement with a BY statement or the KEY= option. How can you use the value of __IORC__?

- a. to determine whether the index specified on the KEY= option is a valid index
- b. to determine the number of observations that were updated in the master data set
- c. to determine the status of the I/O operation
- d. to determine the number of observations that could *not* be updated in the master data set

5. Which PROC DATASETS step creates an integrity constraint named val_age on the data set Survey to ensure that values of the variable **age** are greater than or equal to 18?

- a. proc datasets nolist;
   modify age;
   ic create val_age=check(where(age>=18));
   quit;
- b. proc datasets nolist;
   modify Survey;
   ic create val_age=check(age>=18);
   quit;
- c. proc datasets nolist;
   modify survey;
   integrity constraint
     val_age=check(where(age>=18));
   quit;
- d. proc datasets nolist;
   modify survey;
   ic create val_age=check(where(age>=18));
   quit;

6. Which statement about using the MODIFY statement in a DATA step is true?

- a. MODIFY creates a second copy of the data while variables in the data are being matched with a WHERE clause and then deletes the second copy.
- b. You cannot modify the descriptor portion of the data set using the MODIFY statement.
- c. You can use the MODIFY statement to change the name of a variable.
- d. If the system terminates abnormally while a DATA step that is using the WHERE statement is processing, SAS automatically saves a copy of the unaltered data set.

7. Which of the following statements about audit trails is true?

- a. They create historical versions of data so that a copy of the data set is saved each time the data is replaced.
- b. They record information about changes to observations in a data set each time the data set is replaced.
- c. They record information about changes to observations in a data set each time the data is modified in place.
- d. The audit trail file has the same name as the SAS data file it is monitoring, but has #AUDIT at the end of the data set name.
