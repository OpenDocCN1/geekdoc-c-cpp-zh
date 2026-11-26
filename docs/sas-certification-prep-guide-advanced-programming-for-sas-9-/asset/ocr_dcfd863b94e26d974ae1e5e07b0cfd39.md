# How Generation Numbers Change

When you use the GENNUM= option, you can refer to either the absolute or relative generation number. It's helpful to understand how generation numbers change so that you can identify the generation you want to process.

First, consider how SAS names generation data sets. The first time a data set with generations in effect is replaced, SAS keeps the replaced data set and appends a four-character version number to its member name, which includes the pound symbol (#) and a three-digit number. That is, for a data set named A, the replaced data set becomes A#001. When the data set is replaced for the second time, the replaced data set becomes A#002. That is, A#002 is the version that is chronologically closest to the base version. The table below shows the result after three replacements.

| Data Set Name | Explanation |
|---|---|
| A | base (current) version |
| A#003 | most recent (youngest) historical version |
| A#002 | second most recent historical version |
| A#001 | oldest historical version |

The limit for version numbers that SAS can append is #999. After 1000 replacements, SAS rolls over the youngest version number to #000.

Now we will consider how absolute and relative generation numbers (specified on the GENNUM= option) change. Each time SAS creates a new generation, the absolute generation number increases sequentially. As older generations are deleted, their absolute generation numbers are retired.

In contrast, the relative generation number always refers to generations in relation to the base generation. The base or current generation is always 0 and -1 is the youngest historical version.

The following table shows data set names and their absolute and relative GENNUM= numbers.

# Table 18.6 Data Set Names with GENNUM= Numbers

| Iteration | SAS Code | Data Set Names | GENNUM=Absolute Reference | GENNUM=Relative Reference | Explanation |
|---|---|---|---|---|---|
| 1 | data Year (genmax= 3); | Year | 1 | 0 | The data set Year is created, and three generations are requested. |
| 2 | data Year; | Year | 2 | 0 | Year is replaced. Year from iteration 1 is renamed Year#001. |
| | | Year#001 | 1 | -1 | |