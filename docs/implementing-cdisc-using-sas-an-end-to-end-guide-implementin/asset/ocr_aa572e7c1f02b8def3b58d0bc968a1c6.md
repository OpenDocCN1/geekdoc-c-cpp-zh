The %MERGSUPP macro was designed for this task. It can either be used to merge supplemental qualifiers from a specified list of domains or, if the DOMAINS parameter is left blank, to merge in all supplemental qualifiers with all parent domains in a given source library. This macro is below, followed by an explanation of certain points along the way.

```
* --------------------------------------------------;
* Merge supplemental qualifiers into the parent SDTM domain;
* This can either be for an entire library or for specified
* domains;
* --------------------------------------------------;
%macro mergsupp(sourcelib=library, outlib=WORK, domains= , suppqual=0);
%local domain;
%** de-normalize suppqual and merge into the given domain;
%macro domainx(domain= , suppqual=0);
%local suppdata idvar varlist nvars;
%if &suppqual %then
%let suppdata=&suppqual;
%else
%let suppdata=supp&domain;
;
%* count the number of supplemental qualifiers for the given
domain;
proc sort
data = &sourcelib..&suppdata
out = nvars
nodupkey
where domain=upcase("&domain");
by qnam idvar;
run;
data _null_;
set nvars end=eof;
by qnam idvar;
length varlist $200;
retain varlist;
if not first.qnam then
put 'PROB. 'LEM: More than one IDVAR for the domain-- '
rdomain= qnam=idvar ;
else
do;
nvars + 1;
varlist = trim(varlist) || " " || trim(qnam);
end;
```