


```sas
proc import
    out = define_header
    datafile = "&path\&metadata"
    dbms=excelcs
    replace;
    sheet="DEFINE_HEADER_METADATA";
run;
```

### 确定这是SDTM定义文件还是ADAM定义文件
并为程序其余部分设置标准宏变量；

```sas
data _null_;
   set define_header;

   if upcase(standard) = 'ADAM' then
       call symput('standard','ADAM');
   else if upcase(standard) = 'SDTM' then
       call symput('standard','SDTM');
   else
       put "ERROR: CDISC standard undefined in define_header_metadata";
run;
```

### 获取“目录”级数据集元数据

```sas
proc import
    out = toc_metadata
    datafile = "&path\&metadata"
    dbms=excelcs
    replace;
    sheet = "TOC_METADATA" ;
run;
```

### 获取变量元数据

```sas
proc import
    out = VARIABLE_METADATA
    datafile = "&path\&metadata"
    dbms=excelcs
    replace;
    sheet = "VARIABLE_METADATA";
run;
```

### 获取代码列表元数据

```sas
proc import
    out = codelists
    datafile = "&path\&metadata"
    dbms=excelcs
    replace;
    sheet = "CODELISTS" ;
run;
```

### 获取计算方法元数据

```sas
proc import
    out = compmethod
    datafile = "&path\&metadata"
    dbms=excelcs
    replace;
    sheet = "COMPUTATION_METHOD" ;
run;
```

### 获取值级元数据

```sas
proc import
    out = valuelevel
    datafile = "&path\&metadata"
    dbms=excelcs
    replace;
    sheet = "VALUELEVEL_METADATA" ;
run;
```

%if "&standard" = "ADAM" %then
%do;

### 获取分析结果元数据

```sas
proc import
    out = analysisresults
    datafile = "&path\&metadata"
    dbms=excelcs
    replace;
    sheet = "ANALYSIS_RESULTS" ;
run;
```

### 获取外部链接元数据

```sas
proc import
    out = externallinks
    datafile = "&path\&metadata"
    dbms=excelcs
    replace;
    sheet = "EXTERNAL_LINKS" ;
run;
```

%end;

### 对需要编码以便浏览器正确显示的源文本使用HTML编码

%if "&standard" = "ADAM" %then
%do;

```sas
data toc_metadata;
    length documentation $ 800;
    set toc_metadata;

    documentation = htmlencode(documentation);
    ** convert single quotes to double quotes;
    documentation = tranwrd(documentation, '''', '"');
    ** convert double quotes to html quote;
    documentation = tranwrd(trim(documentation), '"', '&quot;');
format documentation $800.;
%end;
```

```sas
data variable_metadata;
  length comment $ 2000;
  set variable_metadata;
  format comment $2000.;
  informat comment $2000.;
  origin = htmlencode(origin);
  label = htmlencode(label);
  comment = htmlencode(comment);
```

### 对于ADAM，连接ORIGIN/"SOURCE"和COMMENT以形成"SOURCE/DERIVATION METADATA"

```sas
if "&standard" = "ADAM" and origin ne '' and comment ne '' then
  comment = "SOURCE/DERIVATION: " || left(trim(origin)) || ' ' ||
            "DERIVATION: " || left(trim(comment));
else if "&standard" = "ADAM" and origin ne '' and comment ne '' then
  comment = "SOURCE/DERIVATION: " || left(trim(origin));
comment = "SOURCE: " || left(trim(origin));
if "&standard" = "ADAM" and origin = '' and
   comment ne '' then
  comment = "DERIVATION: " || left(trim(comment));
run;
```

```sas
data codelists;
  set codelists;
  codedvalue = htmlencode(codedvalue);
  translated = htmlencode(translated);
run;
```

```sas
data compmethod;
  set compmethod;
  computationmethod = htmlencode(computationmethod);
run;
```

```sas
data valuelevel;
  length comment $ 2000;
  set valuelevel;
  format comment $2000.;
  informat comment $2000.;
  origin = htmlencode(origin);
  label = htmlencode(label);
  comment = htmlencode(comment);
```

### 对于ADAM，连接ORIGIN/"SOURCE"和COMMENT以形成"SOURCE/DERIVATION"元数据

%if %upcase("&standard") = "ADAM" %then
%do;

```sas
if upcase("&standard") = "ADAM" and origin ne '' and comment ne '' then
  comment = 'SOURCE: ' || left(trim(origin)) || 'DERIVATION: ' || left(trim(comment));
else if upcase("&standard") = "ADAM" and origin ne '' and comment = '' then
  comment = 'SOURCE: ' || left(trim(origin));
if upcase("&standard") = "ADAM" and origin = '' and comment ne '' then
  comment = 'DERIVATION: ' || left(trim(comment));
run;
```

%end;

%if %upcase("&standard") = "ADAM" %then
%do;

```sas
data analysisresults;
length programmingcode $800. docleafid $40.;
set analysisresults;
where displayid ne '';
arrow + 1;
selectioncriteria = htmlencode(selectioncriteria);
paramlist = htmlencode(paramlist);
reason = htmlencode(reason);
documentation = htmlencode(documentation);
if index(documentation, '[r]')>0 then
docleafid = substr(documentation, index(documentation,'[r]')+3,
index(documentation, '[r]')-index(documentation,'[r]')-3);
else
docleafid = '.';
programmingcode = htmlencode(programmingcode);
** convert single quotes to double quotes;
programmingcode = tranwrd(programmingcode, '''', '"');
** convert double quotes to html quote;
programmingcode = tranwrd(programmingcode, '"', '&quot;');
format programmingcode $800.;
run;
```

### 确保DISPLAYID和RESULTID的唯一性并创建组合ID

```sas
data analysisresults;
set analysisresults;
by displayid notsorted;
drop resultnum;
retain resultnum;
if first.displayid then
resultnum = 0;
resultnum + 1;
```

```sas
if not(first.displayid and last.displayid) then
   arid = trim(displayid) || ".R." || put(resultnum,z2.);
else
   arid = displayid;
run;
```

### 如果DOCLEAFID非缺失，则从EXTERNAL_LINKS合并标题

```sas
proc sort
   data = analysisresults;
   by docleafid;
run;

proc sort
   data = externallinks (keep = leafid title
   out = doc_links   rename=(leafid=docleafid title=doctitle));
   by docleafid;
run;

data analysisresults;
   merge analysisresults (in = inar) doc_links (in = indoc_links);
   by docleafid;

   if inar;
   ** if the leaf ID exists, then the title of the leaf ID will be printed
   ** and can be removed from DOCUMENTATION;
   if indoc_links then
   documentation = tranwrd(documentation, '[r]' || trim(docleafid) ||
                           '[\r]', " ");

run;

proc sort
   data = analysisresults;
   by arrow;
run;
```

%end;

### 创建定义文件头部部分

```sas
filename dheader "&path/define_header.txt";
data define_header;
   set define_header;

file dheader notitles;

creationdate = compress(put(datetime(), IS8601DT.));

put @1 '<?xml version="1.0" encoding="ISO-8859-1" ?>' /
   @1 '<xml-stylesheet type="text/xsl" href="" />' /
```

```sas
@1 *<-- ********************************************************************** --> /
@1 *<-- File: defines.xml ---------------------------------------------------> /
@1 *<-- Date: &sysdate9. ---------------------------------------------------> /
@1 *<-- Description: Define.xml file for ' &studyname ' --> /
@1 *<----------------------------------------------------------------------> /
@1 *<ODM' /
@3 *xmlns="http://www.cdisc.org/ns/odm/v1.2" /
@3 *xmlns:xsi="http://www.w3.org/2001/XMLSchema-Instance" /
@3 *xmlns:xlink="http://www.w3.org/1999/xlink" /
@3 *xmlns:def="http://www.cdisc.org/ns/def/v1.0" /
%if "&standard" = "ADAM" %then
@3 *xmlns:adamref="http://www.cdisc.org/ns/ADaMRes/DRAFT" /
;
%if "&studySchemalocation" = "" %then
@3 *xsi:schemaLocation="" /
@3 *FileOID="&fileoid" /
@3 *ODMVersion="1.2" /
@3 *FileType="Snapshot" /
@3 *CreationDateTime="&creationdate" "> /
@1 *<Study OID="&studyoid"> /
@3 *<GlobalVariables> /
@5 *<StudyName> &studyname </StudyName> /
@5 *<StudyDescription> &studydescription </StudyDescription> /
@5 *<ProtocolName> &protocolname </ProtocolName> /
@3 *</GlobalVariables> /
%if "&standard" = "CDISC" %then
@5 *Name="&studyname, Data Definitions" /
@5 *Description="&studyname, Data Definitions" /
@5 *def:DefineVersion="1.0.0" /
@5 *def:StandardName="&standard" /
%if "&standard" = "ADAM" %then
@5 *def:StandardVersion="&version" />
%else
%do;
@7 *<def:SupplementalDoc> /
@7 *<def:DocumentRef leafID="Suppdoc"> /
@5 *<def:SupplementalDoc> /
@5 *<def:leaf ID="Suppdoc" xlink:href="dataguide.pdf"> /
@7 *<def:title>Data Guide</def:title> /
%end;
%else %if "&standard" = "SDTM" %then
%do;
@5 *<def:AnnotatedCRF> /
@5 *<def:DocumentRef leafID="blankcrf"> /
@5 *<def:AnnotatedCRF> /
@5 *<def:leaf ID="blankcrf" xlink:href="blankcrf.pdf"> /
@7 *<def:title>Annotated Case Report Form</def:title> /
%end;
@5 *</def:leaf>;
run;
```


