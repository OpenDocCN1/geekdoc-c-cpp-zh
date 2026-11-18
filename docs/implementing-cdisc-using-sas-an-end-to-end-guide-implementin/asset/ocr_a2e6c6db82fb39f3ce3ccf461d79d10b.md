```
** assign variable order and labels;
data adtte;
   retain adtteKEEPSTRING;
   set EMPTY_adtte adtte;
run;

**** SORT adtte ACCORDING TO METADATA AND SAVE PERMANENT DATASET;
%make_sort_order(metadatafile=&metadatafile, dataset=ADTTE)

proc sort
   data=adtte(keep = &adtteKEEPSTRING)
   out=adm.adtte,
   by &adtteSORTSTRING;
run;
```

+   From ADEF, the first worsening or pain improvement event is saved and merged with ADSL and ADAE.

+   From ADAE, the first treatment-emergent pain-related AE is kept and merged with ADSL and ADAE.

+   Condition-based code exists for each censoring reason. Note the use of the SRC-- variables for traceability back to other ADaM datasets. The ADaM IG mentions that “traceability is built by clearly establishing the path between an element and its immediate predecessor.” As such, despite the reserved name of SRCDOM, which implies that the source is an SDTM domain, the referenced source is actually another ADaM dataset. Note also, however, that the SRCSSEQ variable is still from the original SDTM source that was carried over to the ADaM dataset. For this example, this is acceptable because the SRCSSEQ variables still uniquely identifies subjects’ data records. This will not always be the case because one record from an SDTM source file can sometimes be used for multiple ADaM records (for example, when a Last Observation Carried Forward algorithm is implemented). In situations where the SDTM --SEQ variable does not uniquely identify an ADaM record, the variable ASEQ can be added to the ADaM data for traceability purposes.

# Chapter Summary

Analysis datasets are a perfect complement to the SDTM. While the SDTM serves the purpose of providing all data as collected (at least those data that ultimately could be used, in some way, to evaluate a product’s safety or efficacy), ADaM provides analysis-ready data that can quickly be used for producing (or re-producing) important study results.

In this chapter, we illustrated the implementation of ADaM using fairly straightforward, though somewhat common, examples. For some of the common ADaM creation tasks, such as converting SDTM --DTC dates to SAS dates and merging supplemental qualifiers into a parent domain, macros have been provided for standardizing the process. Many other macros introduced during the Base SAS SDTM implementation in Chapter 3 were also applied here, thus illustrating that the advantages of setting up your specifications and metadata ahead of time apply to the ADaM creation process as well.