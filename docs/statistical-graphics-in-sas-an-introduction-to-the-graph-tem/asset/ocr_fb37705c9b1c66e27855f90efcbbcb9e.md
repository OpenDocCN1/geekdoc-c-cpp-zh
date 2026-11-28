GraphData style elements, and how styles are used to control the display of groups of observations (for example, with data grouped by sex or other categorical variables). The section “An All-Color Style” on page 145 explains how to construct a style where groups are only distinguished by color (and not by marker or line differences). The section “Color Changes in a Survival Plot” on page 148 demonstrates how to modify colors in the Kaplan-Meier survival plot. The section “Direct Style Modifications” on page 149 explains more about colors and provides additional examples of style modification.

# 3.1 ODS Styles

The definition of a style is provided by a style template. The following step lists the names of all style templates:

```
proc template;
list styles;
run;
```

The results of this step are not displayed, but a few of the style templates in the list include: Styles.Analysis, Styles.Default, Styles.Journal, Styles.Journal2, Styles.Listing, Styles.Rtf, and Styles.Statistical. These templates define the styles that are most often used for statistical work. The STATISTICAL style is used by default in SAS/STAT documentation and in this book.

The following step displays the STATISTICAL style template:

```
proc template;
source styles.statistical;
run;
```

The first two lines of the results are as follows:

```
define style Styles.Statistical;
parent = styles.default;
```

The parent for the STATISTICAL style is the DEFAULT style, so the STATISTICAL style inherits many of its properties from the DEFAULT style. The following step displays the DEFAULT style:

```
proc template;
source styles.default;
run;
```