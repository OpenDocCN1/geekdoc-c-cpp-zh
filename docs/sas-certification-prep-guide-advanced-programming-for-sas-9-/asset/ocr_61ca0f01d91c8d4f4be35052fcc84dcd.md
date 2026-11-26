data in a particular way. For example, suppose you have airline data and you want to create several custom formats that you can use for your report-writing tasks. You need formats that

+   - group airline routes into zones
+   - label airport codes as International or Domestic
+   - group cargo revenue figures into ranges.

The following PROC FORMAT step creates these three formats:

```
libname library 'c:\sas\newmts';
proc format lib=library;
   value Routes
      'Route1' = 'Zone 1'
      'Route2' = 'Route4' = 'Zone 2'
      'Route5' = 'Route7' = 'Zone 3'
      ' ' = 'Missing'
      other = 'Unknown';
   value Dsest
      'AKL','AMS','ARN','ATH','BKK','BRU',
      'CBR','CCU','CDG','CPH','CPT','DEL',
      'DXB','FBU','FCO','FRA','GLA','GVA',
      'HEL','HKG','HND','JED','JNB','JRS',
      'LHR','LIS','MAD','NBO','PEK','PRG',
      'SIN','SYD','VIE','WLG' = 'International'
      'ANC','BHM','BNA','BOS','DFW','HNL',
      'IAD','IND','JFK','LAX','MIA','MIA',
      'MSY','ORD','PWM','RDU','SEA','SFO' = 'Domestic';
   value revfmt
      . = 'Missing'
      low - 10000 = 'Up to $10,000'
      10000 <= 20000 = '$10,000+ to $20,000'
      20000 <= 30000 = '$20,000+ to $30,000'
      30000 <= 40000 = '$30,000+ to $40,000'
      40000 <= 50000 = '$40,000+ to $50,000'
      50000 <= 60000 = '$50,000+ to $60,000'
      60000 <= HIGH = 'More than $60,000';
run;
```

![](bbox=[0.203, 0.665, 0.24, 0.69])

If you choose to run this example code, be sure to change the path in the LIBNAME statement to a storage location in your operating environment.

The PROC FORMAT step creates three formats: SROUTES, and SDEST., which are character formats, and REVFMT., which is numeric.

SROUTES, groups airline routes into zones. In SROUTES,

+   - both single values and ranges are assigned labels
+   - missing values are designated by a space in quotation marks and are assigned the label "Missing"
+   - the keyword OTHER is used to assign the label "Unknown" to any values that are not addressed in the range.

SDEST. labels airport codes as either International or Domestic. In SDEST.,

+   - unique character values are enclosed in quotation marks and separated by commas
+   - missing values and values not included in the range are not handled in this format.