# ADVANCED RECIPE:
Parsing a CSV File with readAsText

By now you should be excited about the prospects that the FileReader interface provides for processing files in the client browser. This methodology can move processing that has been problematic to the client side. One such data that is typical is the import of files such as comma-separated value (CSV) formatted data documents. Typically, the file is uploaded to the server and then parsed either immediately or on a scheduled basis, and then it is imported into a database for use in the website or application. This process can end up using precious server cycles.

In this recipe, we will show an alternative available with HTML5 by using the readAsText method. The recipe will allow the user to select a local CSV file. The file will then be read and parsed in the client's browser, showing the rows and fields. Note, though, that the CSV parsing logic in this recipe does not deal with the intricacies of CSV structures. There are multiple locations on the web where you can find robust parsing algorithms for CSV files. This recipe is meant more to show the flow of using the FileReader and the readAsText method. Once parsed, the fields could be put into JSON strings and sent via an Ajax web service call to a server for processing.

Besides the new method, readAsText, the recipe will also employ a function on the FileReader called abort. This method allows the script or user to abort the read process. When the abort method is called and successful, an ABORT_ERR is thrown by the FileReader to verify that the abort has occurred. The FileReader has five possible errors that can be thrown because of issues reading the file or Blob provided, as shown in Table 14.3.

Table 14.3 Possible FileReader Errors

| Error Constant | Value | Explanation |
|---|---|---|
| NOT_FOUND_ERR | 1 | An error is thrown when the file to be read is not found. |
| SECURITY_ERR | 2 | An error is thrown when a file may have changed while a read occurred, a file is being deemed unsafe, or too many reads are being made on the file. |
| ABORT_ERR | 3 | An error is thrown when the abort method is called. |
| NOT_READABLE_ERR | 4 | The file cannot be read. Typically, this is because of permissions on the file. |
| ENCODING_ERR | 5 | An error is thrown when a readAsDataURL result is not in the form of a data URL. This is not for encoding issues with reading files as text. |