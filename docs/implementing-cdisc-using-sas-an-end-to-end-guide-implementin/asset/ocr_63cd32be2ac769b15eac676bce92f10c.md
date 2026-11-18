The codelist metadata is described in the following table.

# Table 2.3: Codelist Metadata

| Excel Column | Description |
| :--- | :--- |
| CODELISTNAME | The unique short name of the codelist. This is also used for the codelist OID in the define.xml file. For codelists that come from published CDISC-controlled terminology, you can find this name in the "CDISC submission value" column in blue highlighting. Otherwise, you can define this CODELISTNAME as you need to. |
| RANK | This is an optional rank order for the codelist item. If alphabetical order is sufficient, then RANK can be left blank. However, if the coded terms should be listed in a non-alphabetical order that makes more sense, then RANK should indicate that ordering. |
| CODEDVALUE | This is the value that you will find in the SDTM file in the result field, for example. For codelists that come from published CDISC-controlled terminology, you can find these values in the "CDISC submission value" column (not highlighted in blue). Otherwise, you can define these values as needed for your project. |
| TRANSLATED | The text "translation" of the CODEDVALUE, which is oftentimes the same as CODEDVALUE. For codelists that come from published CDISC-controlled terminology, you can find these translated values in the "CDISC synonym(s)" column. If the "CDISC synonym(s)" column is blank, you can copy the value of the "CDISC submission value" over for this value. If this is not for a CDISC-controlled term, then you can define these values as needed for your project. |
| TYPE | The data type of the codelist. This can be text, float, or integer. |
| CODELISTDICTIONARY | This is the name of the external codelist dictionary. It is populated for externally defined codelists only (for example, MedDRA). |