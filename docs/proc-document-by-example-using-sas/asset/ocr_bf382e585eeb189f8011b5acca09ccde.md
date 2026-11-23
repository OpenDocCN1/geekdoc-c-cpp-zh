# The OBSTITLE Statement

Object subtitles work similarly to titles. There are a couple of minor differences worth noting. You can adjust the justification of subtitles. Another difference is that there is no SAS global statement affecting subtitles.

# Syntax of the OBSTITLE Statement

```
OBSTITLE<=n> output-object <'text'> <SHOW>/< JUST= LEFT | CENTER | RIGHT>;
```

By default the first SUBTITLE line is the line that says “The procedure-name PROCEDURE.” This is called the procedure line, and people often want to omit it from their final reports. Although the ODS NOPROCTITLE option can remove the line with the procedure name, once the output is stored in the document, changing the ODS NOPROCTITLE or PROCTITLE options no longer affects the replay.

Returning to the MYLIB.CHAP7 document, Program 7.13 shows how to remove the line “The REG Procedure” from the printed output. In addition, it performs some other housekeeping with titles that make the final appearance more uniform.

# Program 7.13: Customizing Titles and Subtitles

```
ods file=program7_13.pdf;
proc document name=mylib.chap7;
   dir example\reg;
   obtitle parameterestimates#1 "SASHELP.CLASS Analysis";
   setlabel parameterestimates#1 "Table 1: Parameter Estimates";
   obtitle2 parameterestimates#1 "Table 1: Parameter Estimates";
   obtitle1 parameterestimates#1 ""; /* could put it back */
   obtitle2 parameterestimates#1 "Model: MODEL1";
   obtitle3 parameterestimates#1 "Dependent Variable: Weight";
   obtitle parameterestimates#1 show;
   replay parameterestimates#1;
   run;
   quit;
ods pdf close;
```

Output 7.12 shows that the procedure line is no longer present, but it could be easily restored by putting it back between the quotation marks on the marked line.

# Output 7.12: A Revised First Table from the Example Report