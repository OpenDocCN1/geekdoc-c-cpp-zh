```
{"\-LAOqAyxxHrTwFopQXBMZ": {"count": 9061, "lastvisit": "12/20/2018", "page": "/etc/downloadpdf.html"}, "\-LAOqXgk6F4pjhJNXQS": {"count": 3996, "lastvisit": "12/20/2018", "page": "/"}, "\-LAOwc11QjUvZxACyOL": {"count": 3942, "lastvisit": "12/20/2018", "page": "/cgi-bin/index.html"}, ...}
```

Wee replaced some of the data with . . . because you don't need to see all the items to see how unreadable it looks.

Fortunately, the .dumps() method supports an indent= option in which you can specify how you want to indent the JSON data to make it more readable. Two spaces is usually sufficient. For example, add indent=2 to the code above as follows:

```
et_looping is done, copy new dictionary to JSON string
new_dict = json.dumps(hits, indent=2)
print(new_dict)
```

The output from this print() shows the JSON data in a much more readable format, as shown here:

```
{
 "\-LAOqAyxxHrTwFopQXBMZ": {
 "count": 9061,
 "lastvisit": "12/20/2018",
 "page": "/etc/downloadpdf.html",
 },
 "\-LAOqXgk6F4pjhJNXQS": {
 "count": 3996,
 "lastvisit": "12/20/2018",
 "page": "/",
 },
 ...
}
```

If you use foreign or special characters in your data dictionary and you want to preserve them, add ensure_ascii=False to your code as follows:

```
new_dict = json.dumps(hits, indent=2, ensure_ascii=False)
```

In our example, the key names in each dictionary are already in alphabetical order (count, lastvisit, page), so we wouldn't need to do anything to put them that way. But in your own code, if you want to ensure the keys in each dictionary are in alphabetical order, add sort_keys=True to your .dumps method as follows:

```
new_dict = json.dumps(hits, indent=2, ensure_ascii=False, sort_keys=True)
```