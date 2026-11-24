Now just a few results to see what we got back:

```
print ("Records Returned: ", df.shape )
print ()
print ("First 3 Records")
print (df.head(3))
```

Run your program using python3 MedicareQuery1.py and you should see results as below. Note: If you get an authentication error, then go back and make sure you put the correct authentication file into your directory. And if necessary, repeat the whole generate-an-authentication-file routine again, paying special attention to the project name selection.

| Records Returned: (112, 5) | |
|---|---|
| First 3 Records | |
| provider_city provider_state | |
| drg_definition average_total_payments average_medicare_payments | |
| 0 GREAT FALLS MT 964 - INTRACRANIAL HEMORRHAGE OR CEREBRAL INFARCTION 11997.11 11008.32 | |
| 1 GREAT FALLS MT 989 - EXTRACRANIAL PROCEDURES W/O CC/MCC 7062.85 5954.81 | |
| 2 GREAT FALLS MT 865 - INTRACRANIAL HEMORRHAGE OR CEREBRAL INFARCTION 7140.80 6145.38 | |
| Visualizing your Data | |

We found 112 records from Great Falls. You can go back and change the query in your program to select your own city and state.

# A bit of analysis next

Okay, now we have established connection with a pretty big-data type of database. Now let's set up another query. We would like to look for patients with "bone diseases and arthropathies without major complication or comorbidity." This is MS_DRG code 554. This is done through one of the most arcane and complicated coding systems in the world, called ICD-10, which maps virtually any diagnostic condition to a single code.

We are going to search the entire inpatient_charges_2015 dataset looking for the MS_DRG code 554, which is "Bone Diseases And Arthropathies Without Major Complication Or Comorbidity," or, in other words, people who have issues with their bones, but with no serious issues currently manifesting externally.