Now consider how you create a correctly structured data set.

# Example

# Overview

Suppose you want to create a format that labels a three-letter airport code with the name of the city where the airport is located. You have a data set, Sasuser.Acities, that contains airport codes and airport cities. However, the data does not have the required variables for the CNTLIN= option.

# Table 17.3 SAS Data Set Sasuser.Acities (Partial Listing)

| City Where Airport is Located | Start Point | Airport Name | Country Where Airport is Located |
| :--- | :--- | :--- | :--- |
| Auckland | AKL | International | New Zealand |
| Amsterdam | AMS | Schiphol | Netherlands |
| Anchorage, AK | ANC | Anchorage International Airport | USA |
| Stockholm | ARN | Arlanda | Sweden |
| Athens (Athinai) | ATH | Hellinikon International Airport | Greece |
| Birmingham, AL | BHM | Birmingham International Airport | USA |
| Bangkok | BKK | Don Muang International Airport | Thailand |

To create a format from this data set, you need to

+   1. List data set variables
+   2. Restructure the data

# Step 1: List Data Set Variables

Remember that you need to have the variables FmtName, Start, and Label. You can submit a PROC CONTENTS step to get a listing of the variables in the Sasuser.Acities data set.

```
proc contents data=sasuser.acities;
run;
```

# Partial Output

| # | Variable | Type | Len | Label |
|---|---|---|---|---|
| 1 | City | Char | 22 | City Where Airport is Located |
| 2 | Code | Char | 3 | Start Point |
| 3 | Country | Char | 40 | Country Where Airport is Located |
| 4 | Name | Char | 50 | Airport Name |