A PROC TEMPLATE step for defining a new template begins with a PROC TEMPLATE statement followed by one or more blocks of statements beginning with a DEFINE statement and ending with an END statement. The final RUN statement is not required. Each template is compiled when SAS encounters the END statement that matches the DEFINE statement.

This template, like all graph templates, begins with a DEFINE STATGRAPH statement followed by a template name. In this case, a graph template called classscatter is created. The next statement in this example is a BEGINGRAPH statement. It provides a place for you to specify options that affect the graph size, the graph border, and the graph background color. Most statements that construct the graph are specified inside the BEGINGRAPH/ENDGRAPH block.1 Graph titles are specified in the GTL on an ENTRYTITLE statement, which follows the BEGINGRAPH statement. System titles (those specified on TITLE and TITLE n statements) and system footnotes do not appear as part of the graph.

For single graphs (as opposed to panels with two or more graphs), the next statement is typically a LAYOUT OVERLAY statement. It is accompanied by an ENDLAYOUT statement, and the statements that create the graph are in between. The LAYOUT OVERLAY statement provides a place for you to specify options that control the ticks, tick labels, axes, axis type, axis labels, grids, and so on. In this case, no options are specified.

The only graph statement is a SCATTERPLOT statement that plots the variable Weight on the Y axis and the variable Height on the X axis. You can use this template to create the scatter plot with the following step:

```
proc sgrender data=sashelp.class template=classscatter;
run;
```

The PROC SGRENDER step consists of simply a data set specification and a template specification. All of the rest of the instructions are in the template. The results are displayed in Figure 1.1.

Alternatively, you can make this plot with PROC SGPLOT and without creating a template as follows:

```
proc sgplot data=sashelp.class;
   title 'Weight By Height';
   scatter y=weight x=height;
run;
```

The input SAS data set is specified in the DATA= option, and the title is specified in the TITLE statement. The SCATTER statement is used to construct the plot with the variable Weight on the Y axis and the variable Height on the X axis. The results are displayed in Figure 1.2. The two plots are identical. When you can use a simple SG procedure step to make the graph you want, you should do so. The GTL is more involved for simpler graphs, but it enables you do make more complex graphs that you cannot make with the SG procedures. Simple GTL examples are provided here to help you create more complex graphs.