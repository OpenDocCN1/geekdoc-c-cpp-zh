# TABLE 2-1 Python JSON Methods for Serializing and Deserializing JSON Data

| Method | Purpose |
| --- | --- |
| json.dump() | Write (serialize) Python data to a JSON file (or stream). |
| json.dumps() | Write (serialize) a Python object to a JSON string. |
| json.load() | Load (deserialize) JSON from a file or similar object. |
| json.loads() | Load (deserialize) JSON data from a string. |

# TABLE 2-2 Python and JSON Data Conversions

| Python | JSON |
| --- | --- |
| Dict | Object |
| List, tuple | Array |
| Str | String |
| Int and float | Number |
| True | True |
| False | False |
| None | Null |

# Loading Data from JSON Files

To load data from JSON files, make sure you import json near the top of the code. Then you can use a regular file open() method to open the file. As with other kinds of files, you can add encoding = "utf-8" if you need to preserve non-ASCII characters in the data. You can also use newline="" to avoid bringing in the newline character at the end of each row. The newline character isn't really part of the data; it's a hidden character to end the line when displaying the data on the screen.

> When experimenting with this code, never name your app json.py. That will change the meaning of import json near the top of the code, and cause the app to show strange error messages when you try to test your code.