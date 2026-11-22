# Chapter 7: Excel Tips

+   - Comparing ODS Excel Formats
+   - TAGSETS.EXCELXP
+   - TAGSETS.MSOFFICE2K
+   - HTML
+   - TAGSETS.CSV
+   - Displaying Help
+   - Using Excel Formats
+   - Preserving Leading Zeros
+   - Alternate Solution
+   - TAGSETS.EXCELXP Tips
+   - Using Excel Formulas in TAGSETS.EXCELXP
+   - Controlling Worksheet Names Manually
+   - Using BY Group Information in Worksheet Names
+   - Using Graph Output in Excel
+   - Preventing Cell Merging in PROC TABULATE
+   - More Excel Tagsets Online

There are actually a few ways to get ODS output into Excel. The primary methods are the TAGSETS.EXCELXP destination, the TAGSETS.MSOFFICE2K destination, and importing ODS HTML into Excel. Each one has strengths and weaknesses, so you may have to choose one based on your current reporting needs. TAGSETS.EXCELXP is the only destination that generates an actual Excel document. The other two are simply variants of HTML that get imported.

# Comparing ODS Excel Formats

You recall from the introduction several ways of creating ODS output for use in Excel. So how do you know which one to use? This section describes the capabilities of each. Depending on your needs, this list should give you a good starting point.

# TAGSETS.EXCELXP

As an Excel input format, TAGSETS.EXCELXP is the most supported ODS output. It has many, many features surfaced by OPTIONS(...) options (see the next tip for how to display these options). It supports multiple worksheet workbooks, ways to embed Excel formats and formulas, lots of print setup options, and many options for controlling title/footnote behavior. On the downside, it does not support images of any type (due to a limitation in the XML file format used).

# TAGSETS.MSOFFICE2K