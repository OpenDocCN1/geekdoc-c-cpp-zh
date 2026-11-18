```
**** ADD OTHER ADAM EXTERNAL LINKS;
%if &standard = "ADAM" %then
%do;
filename leaves="&pathleaves.txt";
data_null;
set externallinks;
file leaves notitles;
put @5 '<def:leaf ID="' leafid +(-1) '"' /
@7 'xlink:href="' leafrepath +(-1) '">' /
@7 '<def:title>' title '<def:title>' /
@5 '</def:leaf>';
run;
%end;
```

```
**** ADD ITEMOID TO VARIABLE METADATA;
data VARIABLE_METADATA;
set VARIABLE_METADATA(rename=(domain = oid));
length itemoid $ 40;
if variable in ("STUDYID","DOMAIN","USUBJID","SUBJID") then
itemoid = variable;
else
itemoid = compress(oid || "." || variable);
run;
```

```
**** CREATE COMPUTATION METHOD SECTION;
filename comp "&path\\compmethod.txt";
data compmethods;
set compmethod;
file comp notitles;
if _n_ = 1 then
put @5 '<!-- ********************************************************** -->' /
@5 '<!-- COMPUTATIONAL METHOD INFORMATION ***** -->' /
@5 '<!-- ********************************************************** -->';
put @5 '<def:ComputationMethod OID="' computationmethodoid +(-1)
'">' computationmethod +(-1) '</def:ComputationMethod>';
run;
```

```
**** CREATE VALUE LEVEL LIST DEFINITION SECTION;
proc sort
data=valuelevel;
where valueliststoid ne "";
by valueliststoid;
run;
```