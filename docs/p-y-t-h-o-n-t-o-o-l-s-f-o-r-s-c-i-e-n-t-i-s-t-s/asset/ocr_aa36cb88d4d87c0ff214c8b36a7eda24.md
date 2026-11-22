JSON will also help you access information on the worldwide web. As a lightweight data-interchange format that's easy for humans to read and for machines to parse, the application programming interfaces (APIs) for many websites pass data using JSON format.

# Saving Data in JSON Format

To see how json works, let's create a Python dictionary for the crew capacity of three famous spacecraft and save it in JSON format. Enter the following in the console:

```
In [130]: import json

In [131]: crew = dict(Mercury=1, Gemini=2, Apollo=3)

In [132]: crew
Out[132]: {'Mercury': 1, 'Gemini': 2, 'Apollo': 3}

In [133]: capsules_data = json.dumps(crew)

In [134]: capsules_data
Out[134]: '{"Mercury": 1, "Gemini": 2, "Apollo": 3}'

In [135]: with open('capsules_data.json', 'w') as f:
    ...:     f.write(capsules_data)
```

The json.dumps() method turns the dictionary into a JSON string. You can write JSON strings to persist files using the open() function in write mode, as you've done before. The new capsules_data.json file should show up in the Spyder File Explorer pane (Figure 12-5).

![](bbox=[0.23, 0.57, 0.52, 0.82])

Figure 12-5: The capsules_data.json file in the File Explorer pane

Note how Spyder uses a special icon to denote the file. Because it's human-readable, you can open it and read its contents just like a text file.