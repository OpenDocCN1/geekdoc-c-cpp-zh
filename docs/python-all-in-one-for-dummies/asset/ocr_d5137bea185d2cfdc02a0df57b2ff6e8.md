| url | img | text |
|---|---|---|
| https://www.allthingspandas.com/python-3-reference-cheat-sheet/ | images/basic28.jpg | Basics |
| https://alansimpson.me/data/science/python/beginner/ | images/beginner29.jpg | Beginner |
| https://alansimpson.me/data/science/python/jupyterbasics/ | images/jupyterbasics26.jpg | Just the Basics |
| https://alansimpson.me/data/science/python/cheatography/ | images/cheatography25.jpg | Cheatography |
| https://alansimpson.me/data/science/python/cheatsheet/ | images/cheatsheet24.jpg | Cheat Sheet |
| https://alansimpson.me/data/science/python/essentials/ | images/essentials25.jpg | Essentials |
| https://alansimpson.me/data/science/python/memento/ | images/memento26.jpg | Memento |
| https://alansimpson.me/data/science/python/modules/ | images/modules25.jpg | Modules |
| https://alansimpson.me/data/science/python/pandas/ | images/pandas25.jpg | Classes |
| https://alansimpson.me/data/science/python/dictionaries/ | images/dictionaries25.jpg | Dictionaries |
| https://alansimpson.me/data/science/python/functions/ | images/functions25.jpg | Functions |
| https://alansimpson.me/data/science/python/whileloops/ | images/whileloops26.jpg | If a While Loops |
| https://alansimpson.me/data/science/python/lists/ | images/lists26.jpg | Lists |

FIGURE 3-9: Web-scraped data in Excel.

```
import urllib.request
from bs4 import BeautifulSoup
import csv

# Sample page for practice.
page_url = 'https://freebsdy.s3.amazonaws.com/sample.html'

# Open that page.
req_page = urllib.request.urlopen(page_url)
soup_page = BeautifulSoup(req_page, 'html.parser')

# Isolate the main content block.
main_content = soup_page.find('div', {'id': 'main-content'})

# Create an empty list to hold a dictionary for each item.
links_list = []

# Loop through all the links in the article.
for link in main_content.find_all('a'):
    # Try to get the href, image url, and text.
    try:
        url = link.get('href')
        img = link.find('img').get('src')
        text = link.get_text()
        links_list.append({'url': url, 'img': img, 'text': text})
    # If the row is missing something...
    except AttributeError:
        # ...skip it, don't blow up.
        pass

# Save as a JSON file.
with open('links.json', 'w', encoding='utf-8') as links_file:
    json.dump(links_list, links_file, ensure_ascii=False)

# Save it to a CSV.
with open('links.csv', 'w', newline='') as csv_out:
    # Create the csv.writer object.
    csv_writer = csv.writer(csv_out)
    # Create the header row.
    csv_writer.writerow(['url', 'img', 'text'])
    for row in links_list:
        csv_writer.writerow([row['url'], row['img'], row['text']])

# Just some feedback on the screen.
print("Done!")
```

FIGURE 3-10: The entire python program for scraping to a CSV file.