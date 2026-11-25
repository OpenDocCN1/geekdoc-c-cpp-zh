
among this group of individuals; I wrote everything in SAS and had no experience whatsoever with JMP. In retrospect, this was unfortunate. The power of JMP lies in its ability to quickly and easily explore data in a graphical and interactive environment. Want a regression plot? Drag and drop two variables into the Graph Builder platform. See an outlier? Point and click to highlight the offending observation in the data table. It's much easier to identify and further explore anomalies from a picture than it is from a listing or table full of carefully constructed summary statistics (though JMP provides statistics as well). By the end of this book, I hope to convince other SAS users of the benefits of JMP.

Some SAS-only users may have concerns about reproducing a particular visual display when working in an interactive environment. However, every analysis or graph in JMP produces the working script that generates the result, and this script can be used to regenerate results at any time. For example, go to Help > Sample Data and open the Big Class data table from the alphabetical list of data files. Now go to Analyze > Distribution and select age, sex, height, and weight as Y, Columns and click OK (Figure 1.2 on page 11). Feel free to modify the output by closing panels of summary statistics or adding additional plots as I have done (Figure 1.3 on page 12). From the output, click the red triangle by the text Distributions, then go to Script > Save Script to Script Window. The new window displays the underlying script for the summary results (Figure 1.4 on page 13). If I click the Run Script button in the toolbar (the red running man), the results in Figure 1.3 on page 12 will be regenerated.

### Figure 1.2 JMP Distribution Dialog

![](img/18ac11667c06ef28be00500e68b70893_22_0.png)

### Figure 1.3 Big Class Distribution Output

![](img/18ac11667c06ef28be00500e68b70893_23_0.png)

As mentioned previously, JMP Clinical makes use of CDISC variables that are required within each domain. However, in order for some reports within JMP Clinical to function appropriately or provide the greatest detail, there are often additional variable requirements. To assess what important CDISC variables may be missing from your study, run Check Required Variables under the Studies menu from the Clinical Starter. This report will summarize any analyses that may not run as a result of certain missing variables.

Users new to JMP can review JMP Essentials, Second Edition for help navigating the software and performing basic analyses and graphing [38]. Individuals wanting a better understanding of JMP for statistical analysis can read JMP Start Statistics: A Guide to Statistics and Data Analysis Using JMP, Fifth Edition [39]. Jump into JMP Scripting provides numerous examples and details for those users looking to master JSL [40]. If these books aren't readily available, the Help menu provides access to additional books, tutorials, and sample data. Assistance for JMP Clinical is available from Help > Books > JMP Life Sciences User Guide.

### Figure 1.4 Big Class Distribution Script

![](img/18ac11667c06ef28be00500e68b70893_24_0.png)

## 1.5 Clinical Trial Example: Nicardipine

JMP Clinical ships with sample data from a randomized, placebo-controlled clinical trial of nicardipine hydrochloride, a calcium channel blocker used to treat high blood pressure, angina, and congestive heart failure [41]. The drug comes in both oral and intravenous formulations. Because nicardipine also shows activity on blood vessels in the brain, this clinical trial was designed to ascertain whether there was any benefit in using nicardipine in the treatment of patients who experienced a subarachnoid hemorrhage (SAH), bleeding between the brain and the tissues that cover the brain. Patients were dosed with either intravenous nicardipine (up to 15 mg/kg/hr) or placebo for up to two weeks with the goal of reducing the incidence of delayed cerebral vasospasm, a leading cause of death for individuals experiencing an SAH. The trial randomized 906 subjects at 41 centers in the United States and Canada; 902 participants at 40 sites received treatment and constitute the Safety Population. The remaining four subjects are labeled as screen failures in the sample data. Throughout the book, nicardipine will refer to the drug, while **Nicardipine** will refer to the clinical trial registered within JMP Clinical.

When JMP Clinical first launches, the **Nicardipine** study will automatically be registered for use on the desktop using **Add Study From Folders**. Two folders of data sets are supplied, one for ADaM, in this case only the subject-level data set ADSL; and an SDTM folder containing the following domains: AE (adverse events), CM (concomitant medications), DM (demography), DS (Disposition), EG (ECG test results), EX (exposure), LB (laboratory test results), MH (medical history), SV (subject visits), and VS (vital signs). In case Nicardipine is not available on the desktop within the **Current Study** list, it can be added by going to **Studies > Settings > Load > Nicardipine > OK > Run** (Figure 1.5 on page 14). To make **Nicardipine** available to everyone on a server, a **SAS Server Profile** first needs to be defined under the File menu (see **Add SAS Server Profile** in the documentation). Next, the server can be selected and **Nicardipine** can be added using settings similar to those previously described, though the data will first need to be copied to a location on the server (with separate folders for SDTM and ADaM files). In general, however, when operating on a server, a single individual will likely have the responsibility for adding and managing studies within the software. Studies that you have access to should be available in your **Current Study** drop-down list when JMP Clinical is launched. To work through the examples in this book, I recommend that you work with a local copy of **Nicardipine** to minimize any confusion.

### Figure 1.5 Add Study from Folders Nicardipine Sample Setting

![](img/18ac11667c06ef28be00500e68b70893_25_0.png)

## 1.6 Organization of This Book

While this chapter has served as an introduction and brief literature review, the remaining chapters of this book describe analyses in more specific detail using the Nicardipine study to illustrate the various methodologies. Chapters 2 and 3 discuss an implementation of RBM based on the recommendations of TransCelerate BioPharma [1]. Here, an artificial example is created for Nicardipine using simulated data for several site metrics typically not found within the clinical trial database. Locations of trial sites were modified to include countries in Europe and Asia, and random cities were selected to represent site locations. Chapters 4 and 5 present analyses to identify potentially fraudulent data in your clinical trial. Chapter 6 describes snapshot comparison tools to highlight new and modified data and briefly summarizes the notes features of JMP Clinical. Finally, Chapter 7 serves as a brief epilogue. At the conclusion of each chapter, I suggest areas for possible future development. Your feedback is important to prioritize these potential improvements for future versions of the software.

## References

- 1. TransCelerate BioPharma Inc. (2013). Position paper: Risk-based monitoring methodology. Available at: http://transceleratebiopharmainc.com/.
- 2. Scannell JW, Blanckley A, Boldon H & Warrington B. (2012). Diagnosing the decline in pharmaceutical R&D efficiency. Nature Reviews Drug Discovery 11: 191–200.
- 3. US Food & Drug Administration. (2013). Guidance for industry: Oversight of clinical investigations—a risk-based approach to monitoring. Available at: http://www.fda.gov/downloads/Drugs/.../Guidances/UCM269919.pdf.
- 4. Venet D, Doffagne E, Burzykowski T, Beckers F, Tellier Y, Genevois-Martin E, Becker U, Bee V, Wilson V, Legrand C & Buyse M. (2012). A statistical approach to central monitoring of data quality in clinical trials. Clinical Trials 9: 705–713.
- 5. International Conference of Harmonisation. (1996). E6: Guideline for Good Clinical Practice. Available at: http://www.ich.org/fileadmin/Public_Web_Site/ICH_Products/Guidelines/Efficacy/E6_R1/Step4/E6_R1__Guideline.pdf.
- 6. Baigent C, Harrell FE, Buyse M, Emberson JR & Altman DG. (2008). Ensuring trial validity by data quality assurance and diversification of monitoring methods. Clinical Trials 5: 49–55.
- 7. Morrison BW, Cochran CJ, White JG, Harley J, Kleppinger CF, Liu A, Mitchel JT, Nickerson DF, Zacharias CR, Kramer JM, Neaton JD. (2011). Monitoring the quality of conduct of clinical trials: a survey of current practices. Clinical Trials 8: 342–349.
