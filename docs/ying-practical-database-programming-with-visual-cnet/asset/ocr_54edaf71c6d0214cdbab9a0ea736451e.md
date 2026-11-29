![](bbox=[0.19, 0.1, 0.73, 0.43])

Figure 9.116 Parameter-input page.

```
<?xml version="1.0" encoding="utf-8" ?>
<College xmlns="http://tempuri.org/WebServiceOracleSelect.xsd">
  <Faculty>
    <FacultyID>B798B00</FacultyID>
    <FacultyName>Ying Bai</FacultyName>
    <FacultyPhone>750-778-1148</FacultyPhone>
    <FacultyEmail>ybai@college.edu</FacultyEmail>
  </Faculty>
  <Faculty>
    <FacultyID>MTC-211</FacultyID>
    <FacultyName>Associate Professor</FacultyName>
    <FacultyPhone>750-778-1148</FacultyPhone>
    <FacultyEmail>jsmith@college.edu</FacultyEmail>
  </Faculty>
</College>
<WebServiceOracleSelectResult>
```

Figure 9.117 Running result of the Web method GetOracleSelect.

Finally let's test the Web method GetOracleSelectDataSet(). Close the current running result page and click on the Back button to return to the initial page. Click on the Web method GetOracleSelectDataSet to open its parameter-input built-in Web interface. Enter the selected faculty name Ying Bai and click on the Invoke button to run this method. The running result of this Web method is shown in Figure 9.119.