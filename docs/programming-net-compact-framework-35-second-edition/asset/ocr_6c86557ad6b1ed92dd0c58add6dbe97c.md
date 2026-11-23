```
private string strConn = "Data Source=" +
    @"My Documents\ourProduceCo.sdf";
:
:
SqlCeEngine dbEngine = new SqlCeEngine();
dbEngine.LocalConnectionString = strConn;
:
try
{
    dbEngine.CreateDatabase();
}
catch (SqlCeException exSQL)
{
    MessageBox.Show("Unable to create database at " +
        dbEngine.LocalConnectionString +
        ". Reason: " +
        exSQL.Errors[0].Message );
}
```

We mention error handling because it is a necessary part of production code. Without it, your code is brittle to the touch of all but the most casual user. With it, your code becomes robust enough to withstand the most brutal attack. That being said, you may notice that our sample code in this book has only a minimal amount of error handling (and sometimes none at all). We do this to keep the focus on the subject at hand and to help make the sample programs easier to understand.

# Utility Routines

In any programming environment it is advantageous to have a set of utility routines for performing generic tasks. This is certainly true in the ADO.NET environment, where data is repetitively moved from one tier to another or converted from one format to another. For instance, several ADO.NET methods return an array of data rows, arrays that you might like to convert into a data table so that you can bind it to a control. This “convert from row array to data table” task is a good candidate for being handled by a generic routine. We have written some generic routines for use in this chapter and placed them in the Utl1Data class located in the Utl1Data project at the book’s Web site, www.paulyao.com/cfbook/code.