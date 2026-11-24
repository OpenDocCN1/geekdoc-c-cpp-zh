# Saving scraped data to a JSON file

To save the scraped data to a JSON file, first import the json module near the top of your code, like this:

```
# If you want to dump data to the json file.
import json
```

Then, below the loop (not indented, because you don’t want to repeat the code for each pass through the loop), first open a file, for writing, using the following code. You can name you file anything you like. We’ve opted to name ours links.json:

```
# Save as a JSON file.
with open('links.json', 'w', encoding='utf-8') as links_file:
```

Then, indented under that line, use json.dump() to dump the contents of links_list to the JSON file. We typically add ensure_ascii=false to preserve any non-ASCII characters, but doing so is optional:

```
json.dump(links_list, links_file, ensure_ascii=False)
```

That’s it! After you run the code, you’ll have a file named links.json that contains all the scraped data in JSON format. If you open the file from VS Code, it will look like one long line, because we didn’t add line breaks or spaces to indent. But when you see it as one long line, you can copy and paste it to a site like jsonformatter.org, which will display the data in a more readable format without changing its content, as shown in Figure 3-8.

![](bbox=[0.253, 0.605, 0.885, 0.815])

FIGURE 3-8: Web-scraped data in a JSON file.