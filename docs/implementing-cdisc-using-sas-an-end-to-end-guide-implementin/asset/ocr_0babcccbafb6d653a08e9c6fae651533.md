After you click Finish, the XYZ std CDISC-SDTM standard has been registered into SAS Clinical Data Integration and can be used in SDTM data transformations. Notice how in the above screen capture the customized XP and SUPPPD domains have been loaded as well.

To use this standard, you must make it active. Go to the Clinical Administration tab, right-click on the XYZprogram SDTM drug-program-specific standard, and then select Properties. Under the Properties tab, set the Active status to true, like this:

![](bbox=[0.18, 0.3, 0.75, 0.55])

# SAS Clinical Data Integration Study Setup

Before you start using SAS Clinical Data Integration for SDTM domain creation, a few study-specific setup steps are required. These are the items that you will want to do before beginning your data transformations to the SDTM:

+   1. Set up a clinical study object with standard subfolders to arrange your work.
+   2. Define SAS librefs to point at your source and target datasets.
+   3. Register your source datasets in SAS Clinical Data Integration.
+   4. Define your target datasets in SAS Clinical Data Integration.
+   5. Set general SAS Clinical Data Integration options.