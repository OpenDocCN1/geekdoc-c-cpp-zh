# Figure 4 Fit Plot Created with the GTL

![](bbox=[0.3, 0.11, 0.77, 0.39])

The results are displayed in Figure 4. The graph template statements and options used in this example are explained in detail throughout this book.

These three examples illustrate an important point. In most cases, you can simply enable ODS Graphics and use an analytical procedure to produce your graphs. When you need additional graphs or customized graphs, you can often use an SG procedure to get what you need. However, you can always use the GTL to specify precisely what you need. Using the GTL will almost always be more work, but it gives you the most power. The SG procedures and ODS Graphics are documented in the SAS/GRAPH: Graph Template Language User's Guide, the SAS/GRAPH: Statistical Graphics Procedures Guide, and the SAS/GRAPH Template Language Reference.

This book is organized by type of graph. Alternative ways of creating the same graph are presented together and in parallel. This book provides a gentle, parallel, and example-driven introduction to the GTL and to the SG procedures. Most graphs are produced in at least two ways. One graph is created with the GTL. Whenever possible, the other graph is created more directly with one of the SG procedures. Some graphs are produced by SAS/STAT procedures as well or with additional options. Each example provides prototype code for getting started with the GTL and with the SG procedures. Examples of all of the basic graphs that can be produced by the SGPLLOT, SGSCATTER, and SGPANEL procedures are provided. While you do not need to write template to make many useful graphs, understanding the GTL enables you to create custom graphs that cannot be produced by the SG procedures. It also helps you modify the sometimes complex templates that SAS provides.

Examples of all of the major statements in the GTL are provided. These statements can be classified as follows:

+   - Plot statements specify a number of commonly used displays, including scatter plots, histograms, contour plots, surface plots, and box plots.
+   - Layout statements specify the arrangement of the components of the graph.
+   - Text statements specify the descriptions that accompany graph elements.
+   - Control statements specify the conditional or iterative flow of control.