false) when it is not set. It is not unusual for a procedure to conditionally set dynamic variables. A specification of option=dynamic is ignored when the dynamic variable does not exist. After the existence information is displayed, the value (if any) is displayed.

# Figure 4.9 Contents of a Data Object

| # | Variable | Type | Len | Format | Label |
|---|---|---|---|---|---|
| 1 | BOX_YVAR_X_LEVEL_DATALABEL_O_Y | Num | 8 | | Residual |
| 2 | BOX_YVAR_X_LEVEL_DATALABEL_O_ST | Char | 10 | | |
| 3 | BOX_YVAR_X_LEVEL_DATALABEL_O_X | Char | 1 | | Sex |
| 4 | BOX_YVAR_X_LEVEL_DATALABEL_O_DL | Num | 8 | BEST8. | Index |
| 5 | Residual | Num | 8 | | |
| 6 | Level | Char | 1 | | Sex |
| 7 | OutLabel | Num | 8 | BEST8. | Index |

Figure 4.8 shows that the Y axis column is Residual and the short X axis label is undefined. The PROC CONTENTS information confirms that the data object has a column called Residual for the Y axis and a column called Level with a label of "Sex" for the X axis. The Y axis column name and the X axis column label become the axis labels. The contents information also displays other columns in the data object.1

There are a number of ways that you can modify templates beyond simply adding or replacing text. For example, you can use the dynamic variables that are provided in creative ways, such as using the title as a label for the Y axis: yaxisopts=(label=title . . . ).

1 Data objects come in many varied forms. You should not expect them to be pretty or well organized for display or subsequent processing. Although you can process them in any way you choose, they are designed for input to one or more templates and very little else. On some occasions, extra columns or extra dynamic variables might be created but not used. These represent cases where the procedure writer recognized possibilities for future processing and tried to facilitate them. They might be helpful when they occur, but most data objects or templates do not have such information. This data object has a number of manufactured and verbose names. You often see names like these when the values that are plotted are statistics of some sort or are computed by ODS Graphics.