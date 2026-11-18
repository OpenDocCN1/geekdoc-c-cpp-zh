```
**** GET DEMOGRAPHICS DATA;
proc sort
data=source.demographic
out=demographic;
by subject;
run;
```

```
**** MERGE DEMOGRAPHICS AND FIRST DOSE DATE;
data demog_dose;
merge demographic
dosing;
by subject;
run;
```

```
**** DERIVE THE MAJORITY OF SDTM DM VARIABLES;
options missing = ' ';
data dm;
set dm;
demog_dose(rename=(race=_race));
studyid = 'XYZ123';
domain = 'DM';
usubjid = left(uniqueid);
rfsjdtc = put(subject,3.);
rfstdtc = put(firstdose,yymmdd10.);
rfendtc = put(lastdose,yymmdd10.);
siteid = substr(usubjid,1,1) || "000";
brthdtc = put(dob,yymmdd10.);
age = floor((intck('month',dob,firstdose) -
'01dec1959'd) < day(dob)) / 12);
ageu = 'YEARS';
sex = put(gender,sex_demographic_gender.);
race = put(_race,race_demographic_race.);
armcd = put(trt,armcd_demographic_trt.);
arm = put(trt,arm_demographic_trt.);
country = "USA";
run;
```

```
**** DEFINE SUPPDM FOR OTHER RACE page 59 IG;
data suppdm;
set dm;
keep studyid rdomain usubjid idvar idvarval qnam qlabel qval
qorig qeval;
```

```
**** OUTPUT OTHER RACE AS A SUPP DM VALUE;
if race ne ' ' then
do;
rdomain = 'DM';
qnam = 'RACEOTH';
```