It is a good idea to specifically declare the index variable of a macro loop as a local variable to avoid the possibility of accidentally changing the value of a macro variable that has the same name in other symbol tables.

When the Putloop macro is executed, no code is sent to the compiler, because the %PUT statements are executed by the macro processor. The following messages are written to the SAS log.

# Table 11.20 SAS Log

| Content |
| --- |
| TEACH1 is Hallis, Dr. George |
| TEACH2 is Wickam, Dr. Alice |
| TEACH3 is Forest, Mr. Peter |
| TEACH4 is Tally, Ms. Julia |
| TEACH5 is Hallis, Dr. George |
| TEACH6 is Bertran, Ms. Judy |
| TEACH7 is Hallis, Dr. George |
| TEACH8 is Wickam, Dr. Alice |
| TEACH9 is Forest, Mr. Peter |
| TEACH10 is Tally, Ms. Julia |
| TEACH11 is Tally, Ms. Julia |
| TEACH12 is Bertran, Ms. Judy |
| TEACH13 is Hallis, Dr. George |
| TEACH14 is Wickam, Dr. Alice |
| TEACH15 is Forest, Mr. Peter |
| TEACH16 is Tally, Ms. Julia |
| TEACH17 is Hallis, Dr. George |
| TEACH18 is Bertran, Ms. Judy |

You can also use a macro loop to generate statements that can be placed inside a SAS program step.

# Example

The following macro generates a series of statements within a DATA step. On each iteration, the macro writes a message to the SAS log that puts the current value of the index variable into HEX6. format.

```
%macro hex(start=1,stop=10,incr=1);
    %local i;
    data _null_;
        %do i=start %to %stop %by %incr;
            value=i;
            put "Hexadecimal form of &i is " value hex6.;
        %end;
    run;
%mend hex;
```

Note: The HEX6. format converts a number to hexadecimal format.

Suppose you submit the following call:

```
options mprint mlogic;
%hex(start=20,stop=30,incr=2)
```

Some of the messages that are written to the SAS log when Hex executes are shown below. Notice that according to the MLOGIC messages, the loop stops processing when