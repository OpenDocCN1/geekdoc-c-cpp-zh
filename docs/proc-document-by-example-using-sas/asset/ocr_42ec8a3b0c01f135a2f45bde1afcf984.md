# Description of %alldocs Macro Arguments

Levels= The number of levels deep to show a listing of each document. The default is 1.

LIB= A libref that specifies where to look for documents. If the libref is omitted, the macro provides a list of every document in the system is listed.

```
Program 6.38: %alldocs Macro
%macro alldocs(levels=1,lib=);
%* prints a level 1 listing of all documents in the system;
%**************************************************;
%* invoke proc document to get table of all the documents
%* which will be stored in the table DOCLIST
%**************************************************;
proc document;
title "All Documents";
ods output documents=doclist;
ods trace on;
doc %if(&lib ne )%then lib=&lib.; ;
doc close;
run;
output close;
quit;
%**************************************************;
%* build a new document procedure call consisting of a
%* LIST statement for each line in the data set DOCLIST
%**************************************************;
data _null_;
length command $512;
set doclist end=noreof;
* call proc document before beginning work /*
if _n_ = 1 then do;
call execute('proc document;');
end;
* each line of the data set generates a RUN group of */
* statements to build a listing with a simple title /*
command=cats('list ',name,'/',levels='&levels.;');
call execute ("Title 'Listing of ",name,""");
call execute(command);
call execute('run;');
* finish up by closing the document /*
if noreof then call execute('run; quit;');
run;
* once the run is executed, the newly built PROC DOCUMENT
%* code will spring to life;
%mend;
options mprint ;
ods html file='listings.html' options(pagebreak='no');
%alldocs()
ods html close;
```

Output 6.22: All Documents and Their Listings, Together